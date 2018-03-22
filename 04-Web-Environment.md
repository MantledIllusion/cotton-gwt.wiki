# Web Environment

Vaadin itself has the prime advantage of Java developers only needing to struggle with web stuff if they absolutely need to. Cotton follows this strategy and goes down that path even further, for a lot of situations where developers have to touch stuff so webby even Vaadin does not hide it.


## Query Parameters

In native Vaadin, query parameters can be taken from the Vaadin request. There they are, just the way they were entered; if you want manipulation, do it yourself.

Cotton not only lets you inject them directly into any handled bean, it also lets you define rules on how they have to be in order to be usable for you; from adding a default value automatically when they are missing to validating them against a regular expression, Cotton has your back.


## Cookies

Just like with the query parameters, cookies need to be handled a little complicated in native Vaadin. Plus, handling them can differ when using Vaadins push mode, so that's another thing to consider.

Also like query params, you can inject yourself a cookie into any bean by its name, where you can then also define default values or validate its value against regular expressions.


## Localization

Vaadin leaves localization completely up to the developer, which is fine; such functionality is to high level for what native Vaadin is for.

But not to high level for Cotton.

Configure your localizations in the typical form of message.key->text pairs in resource files for every supported language at the **_CottonUI_**. Now you have localization support everywhere in your application using a static call to **_WebEnv_**._localize()_. Also, the ComponentFactory supports giving message keys as caption/description to it directly when building components, **_WebEnv_** will be used in the background automatically.

On top, your resource files will be auto-scanned, so if a message key is missing for a particular language, you will be notified.


## Navigation

Since you can register views to URLs, why not point to the view class when you want to navigate? Exactly. Simply use **_NavigationTarget_**._of()_ and give the result to **_WebEnv_**._navigateTo()_; done. The **_NavigationTarget_** can also be build up to include as many query parameters as you like using its builder.

Since Vaadin & Cotton are used a lot for Rich Internet Applications (RIA) in business environments there might be situations where the user wants to navigate, but your application doesn't: for example in a classic you-have-unsaved-changes situation.

Instead of using the browser notification trick many websites are doing, the **_CottonUI_** dispatches a **_NavigationAnnouncementEvent_** that every **_EventBusSubscriber_** can simply deny. Used together with Vaadins _@PreserveOnRefresh_ annotation, you can cause the **_CottonUI_** to stay around even on manual navigation or refresh, which gives you one of a kind possibilities for user guidance.


## Authorization

Hiding sensitive information from unauthorized users can be a tough thing to do, and its complexity often enough causes lots of weird code winding through every class handling such information.

In Cotton, you can allow the **_CottonUI_** to handle log in/out of your users. Your user will need to implement the **_User_** interface that has just one method: _hasRights()_.

Using this method enables checking rights against logged in users on the fly, not only allowing simple call like **_WebEnv_**.**_isLoggedIn()_** or **_WebEnv_**._getLoggedInUser()_ for the developer's convenience; it allows the **_CottonUI_** to offer more in-depth functionality.

Using the _@Restricted_ annotation on **_View_** implementations allows per-view limitation of what a user with a specific set of rights can see, not only when the **_View_** is _@Addressed_; but also on every single one of its possible sub **_View_** instances.