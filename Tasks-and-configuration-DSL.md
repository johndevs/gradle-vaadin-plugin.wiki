# Configuration

## Main configuration
```groovy
/*
 * Main Vaadin plugin configuration
 */ 
vaadin {

    /**
     * Vaadin version. Defaults to latest Vaadin 8
     */
    version '8.1.0' 
    
    /**
     * Should the plugin handle the Vaadin dependencies.
     */
    manageDependencies true   //Should the plugin manage the Vaadin dependencies for you. Default is true.

    /**
     * Should the plugin add repositories such as maven central and vaadin addons to the project. 
     */
    manageRepositories true
    
    /**
     * Defines the main source set where all source files will be generated.
     */
    mainSourceSet = sourceSets.main.java

    /**
     * Should Push dependencies and support be added to the project.  
     */
    push false
    
    /**
     * Output server logs to console instead of to file. Might be useful while developing.
     */ 
    logToConsole false
}
```

# Addon configurations
```groovy
vaadinAddon {
    
    /**
     * The author of the Vaadin addon.
     */
    author '' 

    /**
     * The licence of the Vaadin addon.
     */
    license ''
    
    /**
     * The title for the addon as seen in the Vaadin Directory.
     */
    title '' 
    
    /**
     * An array of paths relative to webroot (eg. '/VAADIN/addons/myaddon/myaddon.scss') where CSS and SCSS files for an addon can be found.
     */  
    styles [] 
}
```

# Plugin tasks

When calling tasks, you can supply values for parameters after the command name, prefixed by double hyphens.
Syntax : `gradle <command> --<parameter-name>=<parameter-value>`

For Example:

```
gradle vaadinCreateTheme --name=funky-new-theme-name
```


## vaadinCreateComponent

Creates a new Vaadin Component

### Parameters 
*  ``name`` - The class name of the component. By default *MyComponent*.

## vaadinCreateComposite

Creates a new Vaadin Composite.

### Parameters
* ``name`` -  The class name of the composite. By default *MyComposite*.
* ``package`` - The package where the composite should be placed. By default *com.example.\<component name\>*. 

## vaadinCreateProject

Creates a new Vaadin Project.

### Parameters
* ``name`` -  The application name. By default the project name.
* ``package`` - The package where the application classes will be placed. 
* ``widgetset`` - The widgetset name, if applicable.
By default, if a widgetset is defined, that package is used, otherwise *com.example.\<project name\>* is used.

## vaadinCreateAddonProject

Creates a new Vaadin Project to build an addon for the Vaadin Directory.

## vaadinCreateTheme

Creates a new Vaadin Theme.

### Parameters
* ``name`` -  The name of the theme. By default the project name.

## vaadinCreateAddonTheme

Creates a new theme for a Vaadin Addon project.

### Parameters
* ``name`` -  The name of the theme. By default, if the addon title is used to generated the theme name, 
otherwise *MyAddonTheme* is used.

## vaadinCreateWidgetsetGenerator

Creates a new widgetset generator for optimizing the widgetset

## vaadinCreateTestbenchTest

Creates a new Testbench test.

## Parameters
* ``name`` -  The test class name.
* ``package`` - The test class package.

## vaadinDevMode (Deprecated)

Run Development Mode for easier debugging and development of client widgets.

Deprecated in favor of **vaadinSuperDevMode**

### Configurations
```groovy
vaadinDevMode {
    
    /**
     * Should the internal server be used
     */
    noserver false
    
    /**
     * To what host or ip should development mode bind itself to.
     */
    bindAddress 'localhost'
    
    /**
     * To what port should development mode bind itself to.
     */
    codeServerPort 9997
    
    /**
     * Extra arguments passed to the code server.
     */
    extraArgs null
    
    /**
     * The log level. Possible levels NONE,DEBUG,TRACE,INFO.
     */
    logLevel 'INFO'

    /**
     * Application server to use. Possible application servers are 'payara', 'jetty'.
     */
    server 'payara'

    /**
     * Should application be run in debug mode. When running in production set this to true.
     */
    debug true
    
    /**
     * The port the debugger listens to.
     */
    debugPort 8000
    
    /**
     * Extra jvm args passed to the JVM running the Vaadin application.
     */
    jvmArgs null
    
    /**
     * Should the server restart after every change.
     */
    serverRestart true
    
    /**
     * The port the vaadin application should run on.
     */
    serverPort 8080
    
    /**
     * Should theme be recompiled when SCSS file is changes.
     */
    themeAutoRecompile true
    
    /**
     * Should the application be opened in a browser when it has been launched.
     */
    openInBrowser true
}
```

## vaadinSuperDevMode

Run Super Development Mode for easier client widget development.

### Configurations
```groovy
vaadinSuperDevMode {

    /**
     * Should the internal server be used.
     */
    noserver false
    
    /**
     * To what host or ip should development mode bind itself to.
     */
    bindAddress 'localhost'
    
    /**
     * To what port should development mode bind itself to.
     */
    codeServerPort 9997
    
    /**
     * Extra arguments passed to the code server.
     */
    extraArgs null
    
    /**
     * The log level. Possible levels NONE,DEBUG,TRACE,INFO.
     */
    logLevel 'INFO'
    
    /**
     * Application server to use. Possible application servers are 'payara', 'jetty'.
     */
    server 'payara'
    
    /**
     * Should application be run in debug mode. When running in production set this to false.
     */
    debug 'true'
    
    /**
     * The port the debugger listens to.
     */
    debugPort 8000
    
    /**
     * Extra jvm args passed to the JVM running the Vaadin application.
     */
    jvmArgs null
    
    /**
     * Should the server restart after every change.
     */
    serverRestart true
    
    /**
     * The port the vaadin application should run on.
     */
    serverPort 8080
    
    /**
     * Should theme be recompiled when SCSS file is changes.
     */
    themeAutoRecompile true
    
    /**
     * Should the application be opened in a browser when it has been launched.
     */
    openInBrowser true
}
```
## vaadinCompile

Compiles Vaadin Addons and components into Javascript.

### Configurations
```groovy
vaadinCompile {
    
    /**
     * Compilation style.
     */
    style 'OBF'
    
    /**
     * Should the compilation result be optimized.
     */
    optimize 0
    
    /**
     * Should logging be enabled.
     */
    logEnabled true
    
    /**
     * The log level. Possible levels NONE,DEBUG,TRACE,INFO.
     */
    logLevel 'INFO'
    
    /**
     * Amount of local workers used when compiling. By default the amount of processors.
     */
    localWorkers 2
    
    /**
     * Should draft compile be used.
     */
    draftCompile true
    
    /**
     * Should strict compiling be used.
     */
    strict true
    
    /**
     * What user agents (browsers should be used. By defining null all user agents are used.)
     */
    userAgent null
    
    /**
     * Extra jvm arguments passed the JVM running the compiler
     */
    jvmArgs null
    
    /**
     * Extra arguments passed to the compiler
     */
    extraArgs null
    
    /**
     * Source paths where the compiler will look for source files.
     */
    sourcePaths ['client', 'shared']
    
    /**
     * Should the compiler permutations be collapsed.
     */
    collapsePermutations true
    
    /**
     * Extra module inherits.
     */
    extraInherits null
    
    /**
     * Should GWT be placed first in the classpath when compiling the widgetset.
     */
    gwtSdkFirstInClasspath true
    
    /**
     * (Optional) root directory, for generated files; default is the web-app dir from the WAR plugin
     */
    outputDirectory 'src/main/webapp'
    
    /**
     * Use external Vaadin hosted CDN for compiling the widgetset.
     */
    widgetsetCDN false
    
    /**
     * Should the Vaadin client side profiler be used.
     */
    profiler false
    
    /**
     * Should the plugin manage the widgetset (gwt.xml file).
     */
    manageWidgetset true
    
    /**
     * The widgetset to use for the project. Leave empty for a pure server side project, or to autodetect widgetset.
     */
    widgetset null
    
    /**
     * The widgetset generator to use. Use the FQN of the generator class.
     */
    widgetsetGenerator null
}
```

## vaadinThemeCompile

Compiles a Vaadin SASS theme into CSS.

### Configurations
```groovy
vaadinThemeCompile {
    
    /**
     * The SASS compiler to use. *vaadin*,*compass* and *libsass* are available.
     */
    compiler 'vaadin'
    
    /**
     * Root directory for themes.
     */
    themesDirectory 'src/main/webapp/VAADIN/themes'
    
    /**
     * Should the theme be compressed
     */
     compress true
}
```

## vaadinRun

Runs the Vaadin application on the application server.

### Parameters
* ``stopAfterStart`` - Should the server stop after starting. By default *false*.
* ``nobrowser`` - Do not open browser after server has started. By default *true*.

### Configurations
```groovy
vaadinRun {
    
    /**
     * Application server to use. Possible application servers are 'payara', 'jetty'.
     */
    server 'payara'
    
    /**
     * Should application be run in debug mode. When running in production set this to true.
     */
    debug true
    
    /**
     * The port the debugger listens to.
     */
    debugPort 8000
    
    /**
     * Extra jvm args passed to the JVM running the Vaadin application.
     */
    jvmArgs null
    
    /**
     * Should the server restart after every change.
     */
    serverRestart true
    
    /**
     * The port the vaadin application should run on.
     */
    serverPort 8080
    
    /**
     * Should theme be recompiled when SCSS file is changes.
     */
    themeAutoRecompile true
    
    /**
     * Should the application be opened in a browser when it has been launched.
     */
    openInBrowser true
    
    /**
     * The directory where the compiled application classes are located.
     */
    classesDir project.sourceSets.main.output.classesDir
}
```

## vaadinAddons

Search for addons in the Vaadin Directory.

### Parameters
* ``search`` - String to search for in addons. By default empty string returning all addons in the directory.
* ``sort`` - Sort criteria (options: name,description,date,rating). By default *unsorted*.
* ``verbose`` - Should verbose descriptions be shown. By default *false*.

## vaadinTestbench

### Configurations
```groovy
vaadinTestbench {
    
    /**
     * Should Testbench be enabled when running tests.
     */
    enabled false

    /**
     * What version of testbench should be used.
     */
    version '3.+'

    /**
     * Should the application be run before tests are run.
     */
    runApplication true
}
```

## vaadinTestbenchHub

### Configurations
```groovy
vaadinTestbenchHub {

    /**
     * Should the testbench hub be enabled when tests are run.
     */
    enabled false

    /**
     * The host the hub should be run on.
     */
    host 'localhost'

    /**
     * The port the hub should be run on.
     */
    port 4444
}
```

## vaadinTestbenchNode

### Configurations
```groovy
vaadinTestbenchNode {
    
    /**
     * Should the node be enabled.
     */
    enabled false
    
    /**
     * The hostname of the node.
     */
    host 'localhost'
    
    /**
     * The port of the node.
     */
    port 4445
    
    /**
     * The hub to connect to.
     */
    hub 'http://localhost:4444/grid/register'
    
    /**
     * TA list of browser configurations. 
     * 
     * e.g. 
     * browsers = [[ browserName: 'firefox', version: 3.6, maxInstances: 5, platform: 'LINUX' ],...]. 
     * 
     * See http://code.google.com/p/selenium/wiki/Grid2 for more information about available browsers and settings. 
     * 
     * The browser setting will be stringified into the -browser parameter for the hub.
     */
    browsers []     
}
```

## vaadinSpringBoot

### Configurations
```groovy
vaadinSpringBoot {

    /**
     * The Vaadin starter version to use. This is the library found at https://vaadin.com/directory#!addon/vaadin-spring-boot
     */
    starterVersion '2.+'
}
```


## vaadinAddonZip

Create Vaadin Directory compatible Addon zip archive of the project. Metadata can be configurated with the vaadin.addon.* properties

## vaadinJavadocJar

Generate javadoc from project and package it as a jar.

## vaadinSourcesJar
 
Packages all sources a jar.

## vaadinClassPathJar

Builds a classpath jar that is used for operating systems with limited command lengths (Windows).

## vaadinUpdateAddonStyles

Updates the addon.scss file listing with addons styles found in the classpath.

## vaadinUpdateWidgetset

Updates the widgetset (gwt.xml) file with inherits found from the project classpath.

## vaadinPluginVersionCheck

Checks if the Vaadin plugin is up to date with the latest released version.