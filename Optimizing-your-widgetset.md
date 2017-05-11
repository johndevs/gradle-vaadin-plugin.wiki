You can optimize how the widgetset client side implementations are loaded in the page by using a custom _Widgetset Generator_ (or in client side terms _ConnectorBundleLoaderFactory_). 

For a better description of the different modes have a look at [https://vaadin.com/wiki/-/wiki/Main/Optimizing+the+Widget+Set](https://vaadin.com/wiki/-/wiki/Main/Optimizing+the+Widget+Set) (**Ignore anything in that article related to changing the widgetset xml file, the plugin will manage that for you!**)

To use a custom widgetset generator add the following snippet to your build.gradle:

```gradle
vaadinCompile {
    widgetset 'com.example.DefaultWidgetset' //Must use DefaultWidgetset
    widgetsetGenerator 'com.example.MyWidgetsetGenerator' //Optional: Must be outside of your client package!
}
```

Then run ``gradle vaadinCreateWidgetsetGenerator`` to generate the generator file. 

It will look something like this:
```java
public class MyWidgetsetGenerator extends
        ConnectorBundleLoaderFactory {

    private static final List<Class> eagerComponents = new LinkedList<Class>();
    static {
       
        // Add your eager components here...
        // eagerComponents.add(VerticalLayout.class)

    }

    private static final List<Class> deferredComponents = new LinkedList<Class>();
    static {

        // Add your deferred components here...
        // deferredComponents.add(VerticalLayout.class)
    }    

    private static final List<Class> lazyComponents = new LinkedList<Class>();
    static {

        // Add your lazy components here...
        // lazyComponents.add(VerticalLayout.class)
    }    

    @Override
    protected LoadStyle getLoadStyle(JClassType connectorType) {
        Connect annotation = connectorType.getAnnotation(Connect.class);
        Class componentClass = annotation.value();

        if (eagerComponents.contains(componentClass)) {
            return LoadStyle.EAGER;

        } else if (deferredComponents.contains(componentClass)) {
            return LoadStyle.DEFERRED;

        } else if (lazyComponents.contains(componentClass)) {
            return LoadStyle.LAZY;
        } 

        return super.getLoadStyle(connectorType);
    }
}
```
Now you can modify that generated class to load your widgets with your desired loading strategies.

The next time you run the build the widgetset generator will automatically be included in the widgetset and your widgets will be loaded with your strategy.