# What is Cotton?

Cotton is a Vaadin-based web-frontend framework, mainly suited for RIAs (Rich Internet Applications). It combines the extensive web-capabilities of Vaadin with [Hura](https://github.com/MantledIllusion/hura), a DI (Dependency Injection) framework for frontend injection.

**>>> If you want to start with seeing how Cotton frontends are build**, have a look at the [Cotton-Demo Wiki](https://github.com/MantledIllusion/cotton-demo/wiki); it supplies you with in-depth Cotton tutorials and demo-code ready to check out!

## Vaadin based? Why even extend Vaadin?

Vaadin in itself is an awesome framework targeted to offer Java developers easy web frontend creation with the advantage of only having to struggle with web-specifics when it is absolutely necessary.

Out of this principle, Vaadin offers you an extremely fast start - write a couple of code lines for your own UI implementation, add a label (or similar) as a first content, and (with a little help of spring boot) you will see something to work with in a browser 2 minutes after starting development. The frontend components vaadin delivers cover 95% of the use cases you might have, with an additional 4% when using compositions of those components for creating something special you might require (A BreadCrumb component out of HorizontalLayout, Icons and Labels? Been there!).

As it is with working with every framework, after some time working with Vaadin, you will start creating yourself some helpers and utils for cases that you come across once in a while; may be a component factory that styles all your ComboBoxes alike or something central to retrieve cookies from. This will happen immediately once you start creating a non-one-pager application that has different views available under certain URL paths, you are localizing your application for different languages or your application is growing big enough to require some main event bus. **Eventually you will end up having multiple Vaadin projects, so you will pack up all your little everyday-helpers and put them in a reusable Maven artifact as your own frontend-library; and that's exactly where Cotton already is, so why not benefit by using it from the get-go**?

## Cotton - now that's a strange name for a framework.

Cotton is specialized to help you do more Vaadin in less time, while giving you the frame conditions of MVP to help you keeping your code as clean as possible. Auto-hook presenters to views? Check. Map views to URLs directly? Check. Mark views as restricted and automatically prevent unauthorized users from entering? Check, and that list goes on.

The name Cotton comes from the german idiom **"jmd. in Watte packen"** (eng: **"to wrap someone into cotton wool"**), meaning "to pamper someone" in a sense of keeping someone away from unpleasant experiences.

## Hura Dependency Injection is integrated - Why would I want to have DI in my frontend (and if I have to: seriously, whats wrong about using something more common) ?

### Why DI at all

First, its not like DI is the new kid on the block; its been around quiet a while now and has proven how it can improve development of applications that need to hold big sets of objects representing the functionality and state at any given time.

Despite being hugely advantageous when it comes to managing a pool of objects, using DI has another unarguable benefit: the loose coupling it offers. In a frontend where views are constantly being created, used and closed, having loose coupling helps you dramatically in keeping your code neatly seperated, preventing it from growing into a huge tangled mess over time.

### Why Hura

The big players in the Java DI world (JEE, Spring, etc) are battleproven frameworks whose features are mostly used in backends to couple the components of such backends together: service adaptors, endpoints, converters, DAOs - if you can name it, you can do it. As a result, these frameworks offer a lot of specialized features needed when it comes to instantiation of bean types occurring in backends, such as DI of JPA beans. In these systems, beans are mostly created upon application startup and their lifetime is equal to the system shutdown.

In frontends however, bean pools are much less stable and much more on demand. Beans are continously created, used for a short period of time by just one user, and then destroyed again as the user clicks around in your UI. As a result, the requirements for a DI framework are more focused on seperating bean pools and bean lifecycle management. 

For example, when a user visits an URL, the DI framework might:
* check whether the user is authorized to access that URL
* spontaneously instantiate the view bean bound to that URL
* trigger the view to validate the query parameters
* dynamically inject the view's presenter
* hook it to its view
* hook it to the main event bus
* trigger it to initialize the view.

Then, after the user navigates on, the framework has to unwind everything it has done during injection to make sure the now unused view bean is completely destroyed so it can be garbage collected. There might be singletons that were used by several of the view's sub components, but which were also just alive for the lifetime of that view, as a different instance of the same view currently injected for a whole different user needs its own singleton instance.

These kinds of requirements might also be dealt with using a more established DI framework like Spring, but doing so will be a hassle, as it will constantly feel like an unnatural thing to do.

Hura is specialized for exactly the requirements that are needed for frontend DI, as it provides exhaustive possibilites to intervene anywhere in a bean's lifecycle.