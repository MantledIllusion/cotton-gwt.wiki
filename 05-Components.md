# Components

Vaadin offers a great set of components ready to use and as being said, they cover a huge percentage of use cases a web developer needs to satisfy.

Using them can feel a little stiff though, as using their several settings will most likely end in a series of iterative setter calls on each component.


## Component Factorizing

Cotton offers a **_ComponentFactory_** able to build Vaadins standard components while applying settings to them in one go.

With each build call, it accepts an arbitrary amount of **_OptionPattern_** implementing instances that are applied to the component.

All **_OptionPattern_** implementations feature a builder for fast in-line pattern building. 

Additionally, the method **_OptionPattern_**._of()_ accepts multiple implementations and bundles them into a single pattern; that way, you can compose design patterns that you can statically define one and then reuse as often as needed. For example, you could compose a pattern for the **_ComboBox_** component that sizes, names, styles and configures instances of that type. Now just give the composed pattern to **_ComponentFactory_**._buildComboBox()_, and every **_ComboBox_** returned will be styled alike - great for keeping UI consistency throughout your whole application.


### SizingPattern

The **_SizingPattern_**, as the name suggests, allows you to create an **_OptionPattern_** that sizes all types of components.


### NamingPattern

The **_NamingPattern_** allows setting caption, debug id and mouseover description of any component type.


### StylingPattern

Using the **_StylingPattern_** you can set the icon of components and add an arbitrary amount of CSS styles.


### PresetPattern

The **_PresetPattern_** contains specified builders for configuration patterns of component base types such as **_AbstractOrderedLayout_** (set spacing/margin on **_HorizontalLayout_**/**_VerticalLayout_**/...), **_AbstractTextField_** (set input length, placeholders and more on **_TextField_**/**_TextArea_**) and so on.