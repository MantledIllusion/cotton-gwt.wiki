Now we want to get started with setting up a Cotton application.

# Creating a simple View

We want to show something to the user, so we have to create a view - **_com.mantledillusion.vaadin.cotton.viewpresenter.View_**, to be specific. The abstract class is the basis for all views in Cotton. 

Extending it requires you to overwrite the _buildUI()_ method, which needs an instance of _com.vaadin.ui.Component_ to be returned. This component will be the one the view is displaying; for now, we will just return a Label with a caption we will recognize.

Lastly, we will add the _@Addressed_ annotation to the View; your very first Cotton magic, that will map your view to the URL "**whateverYourDomainIs/MyCotton/home**".

```java
@Addressed("MyCotton/home")
public class HomeView extends View {

	@Override
	protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
		return new Label("My Home View!");
	}
}
```

# Setting up the UI

Just as in native Vaadin, the UI is your root component - you just don't use **_com.vaadin.ui.UI_**, but **_com.mantledillusion.vaadin.cotton.CottonUI_**.

First extend the abstract **_CottonUI_** class, which will require you to implement the _configure()_ method. You can use the given **_TemporalUIConfiguration_** instance to configure some specific settings, but for the beginning, it can be ignored.

More importantly, you will have to return an instance of **_UrlResourceRegistry_**. This registry contains all of the URL->View mappings your application has. For now, these mappings will be static, not dynamic; so we will set up the registry as a static field and return it in the method:

```java
public class MyCottonUI extends CottonUI {

	private static final UrlResourceRegistry URL_REGISTRY = new UrlResourceRegistry();
	
	static {
		URL_REGISTRY.registerViewResource(HomeView.class);
	}
	
	@Override
	protected UrlResourceRegistry configure(TemporalUIConfiguration configuration) {
		return URL_REGISTRY;
	}
}
```

Note how we used _registerViewResource()_ to register the _**HomeView**_ class we created in the first chapter. The registry will take the URL to map the view to from the _@Addressed_ annotation.

# The Server

The simplest way to get started quickly is to use Spring Boot for the application. Or to be more specific: use the <parent> tags in your projects Maven POM.xml and set them to _spring-boot-starter-parent_; afterwards, add the _vaadin-spring-boot-starter_ dependency.

All you have to do then is create an application starter class like this...

```java
@SpringBootApplication
public class CottonUIApplicationStarter {

	public static void main(String[] args) {
		SpringApplication.run(MyCottonUI.class, args);
	}
}
```
..., add ```@SpringUI("*")``` to your **MyCottonUI** class and start everything up using the **_CottonUIApplicationStarter_**_.main()_ method (For example in a run configuration of your IDE).

Spring Boot will start up an embedded Tomcat that runs your Spring Boot application, which will delegate all HTTP requests to your **CottonUI** since we used the * in the _@SpringUI_ annotation. You can access your **CottonUI** by typing **localhost:8080/MyCotton/home** into your browser.

Congratulations, everything is set up!