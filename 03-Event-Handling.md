# MVP

Cotton follows the Model-View-Presenter pattern to support your striving for clean code, so it does not grow into a tangled mess over time.

When looking at the event handling, the VP part of MVP is the thing to focus on first. Sure, events can later cause model changes, but 99% of event handling starts with the user causing a component event on the view the presenter has to handle.

## View<->Presenter

**_com.mantledillusion.vaadin.cotton.viewpresenter.View_** and **_com.mantledillusion.vaadin.cotton.viewpresenter.Presenter_** are there for you for exactly that purpose.

Everything basing on **_com.vaadin.ui.AbstractComponent_** can be listened to by a presenter, which means that everything out of the Vaadin default component set will work; additionally, every custom component you might fetch from the web works as well.

Instead of manually adding listeners to components to listen to them (and such blurring the borders between V and P), components are registered as "active components" on the view. On the presenter, a simple method annotated with **@_com.mantledillusion.vaadin.cotton.viewpresenter.Listen_** is enough to receive any event automatically, allowing loose coupling between presenter and view.

Even creation of the right presenter for the view is taken care of; a simple **_@com.mantledillusion.vaadin.cotton.viewpresenter.Presented_** on the view is enough to set up everything.


## Presenter<->Presenter

It's not only important to keep view and presenter cleanly seperated; since presenters handling an component event often have to trigger other presenters to do something on their view, inter-presenter communication is a thing that could cause tangled code as well.

In Cotton, it is simply impossible to get the presenter instance of a specific view. Instead, Cotton features a powerful event bus all presenters (and all other types extending **_com.mantledillusion.vaadin.cotton.EventBusSubscriber_**) are automatically subscribed on on it.

As with listening to component events, subscribing to bus events just requires a method and an annotation; **_com.mantledillusion.vaadin.cotton.viewpresenter.Subscribe_** to be precise.

Subscribe to events of a specific type, or instead to an super type for subscribing to a whole set of event types simply using the type as method paramter. Deny presenters receiving events from themselves. Specify the event to have specific event properties; without them, the method is not called.