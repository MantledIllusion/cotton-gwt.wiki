# Model Handling

The Vaadin team has made great changes from 7 to 8: instead of relying property binding by name (which can silently be broken by unknowningly changing name or type), bindings are now done on Java8 Lambda basis.


## The native-Vaadin flaw - and how to get rid of it

This 'new-way' of Vaadin binding is quick, safe and clean, but still has the flaw of the developer having to unwrap the sub object out of the model so it can be set to the binder. On models with big sub object trees this can be an annoying thing to do; as if the iterative getter call **model**._getSub().getSubSub().getSubSubSub().getObjectToBind()_ is not already enough, it will most likely be accompanied by consecutive _!=null_ statements to make sure not to fall into a **_NullPointerException_** trap.

This is no problem with Cotton. In Cotton, you do not bind on the model's sub object that contains the value you want to bind; you bind on the model root, statically defining the whole way from root to any sub-sub-sub-sub-object in **_ModelProperty_** instances.

This is possible because Cotton is using [Epiphy](https://github.com/MantledIllusion/epiphy), a small library that simply allows storing POJO trees in **_ModelProperty_** instances with Java8 Lambdas.

So instead of the awful spaghetti code...

```java
String value = null;
if (model != null && model.getSub() != null && model.getSub().getSubSub() != null && model.getSub().getSubSub().getObjectToBind() != null)
	value = model.getSub().getSubSub().getObjectToBind().getStringValue();
}
```

...you can simple write...

```java
String value = STRINGVALUE.get(model, true);
```

..., where the boolean argument just defines that you are okay with receiving null back if any of the intermediate sub objects is null. Of course, you will first have to declare your property model:

```java
public interface ModelProperties {

	public static final ReadOnlyModelProperty<Model, Model> MODEL = ModelProperty.rootChild();

	public static final ModelProperty<Model, Sub> SUB = MODEL.registerChild(
			model -> model.getSub(), (model, sub) -> model.setSub(sub));

	public static final ModelProperty<Model, SubSub> SUBSUB = SUB.registerChild(
			sub-> sub.getSubSub(), (model, subSub) -> sub.setSubSub(subSub));

	public static final ModelProperty<Model, ObjectToBind> OBJECTTOBIND = SUBSUB.registerChild(
			subSub-> subSub.getObjectToBind(), (subSub, objectToBind) -> subSub.setObjectToBind(objectToBind));

	public static final ModelProperty<Model, String> STRINGVALUE = OBJECTTOBIND.registerChild(
			objectToBind-> objectToBind.getStringValue(), (objectToBind, s) -> objectToBind.setStringValue(s));
}
```

See? The model's structure is stored once, cleanly and safely; from that moment on it's smooth sailing. Since epiphy is a seperate, small library, you can ship your API dependency with such a property model so both frontend and backend can benefit.


## Model Access & Binding in MVP

In Cotton you inject a **_ModelContainer_** singleton bean, which (as the name suggests) is just a slot for you to place the model into you want to work with.

The **_ModelContainer_** singleton will then be referenced by 0->n **_ModelAccessor_** instances which allow building and binding components to one **_ModelProperty_** each. This allows having the container in a **_Presenter_** high in the application's bean hierarchy, while downstream **_View_** beans can each have an accessor referencing the container.

It automatically results in a clean seperation of M->V and M->P for the MVP pattern of the application.

The **_ModelAccessor_** can bind every type of property to any type implementing Vaadin's **_HasValue_** interface and for every default Vaadin **_HasValue_** **_Component_** (**_TextField_**, **_ComboBox_**, etc) there is a factory method for fast in-line build&bind.

In addition to just controlling data flow between model<->component, the binding will also control the components activity; if there is no model in the container, the field will automatically be cleared and disabled. Also, if the bound property is read-only, the field will be read-only as well.


## Validation

Validation is an extremely necessary yet stressful thing to do in every application. It may not be that difficult when setting the application up, but validation requirements piling up as the application grows can quickly lead to very complex code that is difficult to maintain and debug, which is why Cotton offers a safe environment so keeping validation as clean as possible is not that much of a problem anymore.


### The problem with Vaadin's Converter-Validator-Chain

In native Vaadin you can hook validators into a binding by adding them to the converter chain when the binding is created. This is a cool technique for input validation, but does not offer any assistence when a value has to be validated depending on another value, because that would be model validation. Vaadin does not split input and model validation explicitly, it just allows you to implement the **_Converter_** interface the way you want (which, to be honest, is the absolutely right thing to do from the framework's side of view). 

And it works fine for simple cases; you can implement a more basic input validator and then, later in the chain, a model validator than covers business logic.

For example, a first input validator would check that the user typed in an amount of money in a valid pattern and a second validator with business logic would check that the amount is <10000$. But sooner or later there will be a requirement to validate that the sum of all amount fields is <10000$.

With standard Vaadin validation you've got a problem. The validator now requires access to the model, because it will not only need access to the amount typed into its own field, but to the amounts of all other amount fields as well. In addition to that, it will not be able to simply take all amounts out of the model; the amount sum validator of field A may only be triggered after the input amount validator of A has confirmed that the pattern of A's input value is correct, but it cannot be guaranteed that the input amount validator of B has already confirmed that B's input is correct as well.

As a result, even for such a simple case, the developer will be required to implement some extensive mechanics that makes sure a validator can actually run at a specific moment, directly resulting in aweful code. 

Of course, the business validation does not have to take place in the conversion chain, it could simply be triggered afterwards, classically when the user wants to submit the form. But that would mean that the developer has to manually find the component a business error belongs to and add it to it.


### Cotton's solution

Cotton offers two-stage validation from the get-go.

The first stage is executed in real time as the user is typing. When the binding is triggered to mirror changes from a field into the model, the **_InputValidator_** of the binding will be triggered to validate that the input suits the model. Since the **_Converter_** interface already extends **_InputValidator_**, every **_Converter_** has the possibility to acknowledge an input before it is converted to property for mirroring into the model; this is similar to what the native Vaadin validation offers.

The second stage is triggered when the **_validate()_** method is called on a **_ModelContainer_** or **_ModelAccessor_** and the first stage does not declare any error, so the raw input is valid. The call applies a specifiable set of **_PropertyValidator_** instances on the model as a whole. Every validator has access to every **_ModelProperty_** and can create errors for every property as well and the errors raised are automatically displayed on the fields bound to their respective properties.

During the second stage, every **_PropertyValidator_** may even define other **_PropertyValidator_** instances that have to run beforehand; Cotton will execute all validators of the set in an order that fits for everyone, with circlic dependencies being detected automatically.


### Backend validation, Frontend Display

If your application is planned at a bigger scale, you might want to do the business validation in a middleware or backend to keep the frontend-backend architecture clean. This can be a hassle, because when the backend returns its validation results, you will need to find the corresponding frontend fields again to show them on.

Since errors are created on **_ModelProperty_** in Cotton instead on fields directly and since those properties are from the seperate library epiphy, you can add the model property tree to your backend's API and return a key->value list when validation, or to be more precise, a propertyname->error list.

This has the advantage of being able to simply use the root model property to look up the child properties by their name. The frontend can implement one **_PropertyValidator_** that calls the backend for validation. It then assigns the validation errors found by the backend to their correct properties by looking them up by their name. Cotton will take care of showing them on the correct components -done.