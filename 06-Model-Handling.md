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

	public static final DefiniteModelProperty<Model, Model> MODEL = ModelProperty.rootChild();

	public static final DefiniteModelProperty<Model, Sub> SUB = MODEL.registerChild(
			model -> model.getSub(), (model, sub) -> model.setSub(sub));

	public static final DefiniteModelProperty<Model, SubSub> SUBSUB = SUB.registerChild(
			sub-> sub.getSubSub(), (model, subSub) -> sub.setSubSub(subSub));

	public static final DefiniteModelProperty<Model, ObjectToBind> OBJECTTOBIND = SUBSUB.registerChild(
			subSub-> subSub.getObjectToBind(), (subSub, objectToBind) -> subSub.setObjectToBind(objectToBind));

	public static final DefiniteModelProperty<Model, String> STRINGVALUE = OBJECTTOBIND.registerChild(
			objectToBind-> objectToBind.getStringValue(), (objectToBind, s) -> objectToBind.setStringValue(s));
}
```

See? The model's structure is stored once, cleanly and safely; from that moment on it's smooth sailing. Since epiphy is a seperate, small library, you can ship your API dependency with such a property model so both frontend and backend can benefit.


## Model Access & Binding in MVP

In Cotton you inject a **_ModelContainer_** singleton bean, which (as the name suggests) is just a slot for you to place the model into you want to work with.

The **_ModelContainer_** singleton will then be referenced by 0->n **_ModelAccessor_** instances which allow building and binding components to one **_ModelProperty_** each. This allows having the container in a **_Presenter_** high in the application's bean hierarchy, while downstream **_View_** beans can each have an accessor referencing the container.

It automatically results in a clean seperation of M->V and M->P for the MVP pattern of the application.