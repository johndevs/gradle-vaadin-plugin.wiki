To get started first follow the Getting Started guides to download Gradle and setup the IDE. 

To create a new Spring Boot project you need to do the following:

1.  Create a new project with an empty **build.gradle**
1.  In **build.gradle** apply the needed plugins
    ```groovy
    plugins {  
        id 'org.springframework.boot' version '1.5.6.RELEASE'
        id 'com.devsoap.plugin.vaadin' version '1.2.3'
    }
    ```
1. Run the ``vaadinCreateProject`` task to create a Spring Boot Vaadin project.
1. Run the project by running either ``vaadinRun`` or ``bootRun`` tasks

See [Building Spring Boot Vaadin Applications With Gradle](https://devsoap.com/building-spring-boot-vaadin-applications-with-gradle/) (external link) for a older but more in-depth how-to.

