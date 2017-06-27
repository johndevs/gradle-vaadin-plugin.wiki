## Using custom client side code in your application

If the standard default components Vaadin ships and the addons in the directory is not enough or you want modify a component on the client side then you will need to include client side code in your project that gets included in your widgetset.

### How to add client side code to your project

There are some conventions you will have to be aware of when developing on the client side.

Lets start by adding a new component to your project by running the following task
```
gradle vaadinCreateComponent --name="ColorLabel"
```

That will create a new component named **ColorLabel** (defining the *\--name* parameter is optional, if none is give a generic name will be given to the component). The created component will consist of three parts, a server side component, a client side component and a connector that connects the two parts together.

Here is how it will look like once you run the **vaadinCreateComponent** task
```
.
├── build.gradle
└── src
    └── main
        ├── java
        │   ├── client
        │   │   └── colorlabel
        │   │       ├── ColorLabelConnector.java
        │   │       └── ColorLabelWidget.java
        │   └── server
        │       └── colorlabel
        │           └── ColorLabel.java
        └── resources
            └── AppWidgetset.gwt.xml

8 directories, 5 files
```

If you have a keen eye you will also notice that a new file was created under resources as well, the *AppWidgetset.gwt.xml* file. This file will tell the client side compiler how to combine all your client side code, both in the project and from your addons into one client side bundle that is loaded by the browser. 

That is it for adding a new component with client side code to your project.

### Debugging client side code

Once you have client side code in your project, it is time to run it. By default when you run your application with the vaadinRun task, the widgetset will be compiled including your clients side code. Once it is run you can test out your funtionality in the browser.

However, in most cases you will want to also set some break points in your code and step through your client side code. To do that the plugin comes with the vaadinSuperDevMode task that allows you to run the application in debug mode. It will do exectly the same as when your run your app with vaadinRun except it will also start a code server that serves up the source code to your browser so you can set break points and step through your code.

Once you have run your app with vaadinSuperDevMode open up your browsers web development tools and select the Javascript debugger and under sources you will find your client side java classes. You can now set break points and stop the execution at any time in the browser. 
