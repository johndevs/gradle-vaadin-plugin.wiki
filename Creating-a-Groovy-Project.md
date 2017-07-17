The plugin supports Groovy projects natively. 

To get started first follow the Getting Started guides to download Gradle and setup the IDE. 

To create a new groovy project you need to do the following:

1.  Create a new project with an empty **build.gradle**
1.  In **build.gradle** apply the needed plugins
    ```groovy
    plugins {
        id 'groovy'
        id 'com.devsoap.plugin.vaadin' version "1.2.0"    
    }
    ```
1. In **build.gradle** add the compile dependency to Groovy
    ```groovy
    dependencies {
        compile 'org.codehaus.groovy:groovy-all:2.4.+'
    }
    ```
1. Run the ``vaadinCreateProject`` task to create a Groovy Vaadin project.
