Alchemist works as an API, but it is ran from your favorite IDE. It only needs to be added as a dependancy to your Java project. For this, Gradle makes things easy.

Step 1 - install the Gradle plugin : for [NetBeans](http://plugins.netbeans.org/plugin/44510/gradle-support), for [Eclipse](https://marketplace.eclipse.org/content/gradle-integration-eclipse-0), for [IntelliJ IDEA](https://www.jetbrains.com/idea/help/gradle.html), etc.

Step 2 - create a new gradle project

Step 3 - in the root directory of your new project, you have a file named build.gradle. just add the two lines above : 

        repositories {
            ... 
            **maven { url "https://jitpack.io" }**
            ...
        }

        dependencies {
            ...
            **compile 'com.github.brainless-studios:alchemist:-SNAPSHOT'**
            ...
        }

Finaly, refresh gradle dependancies by right clicking on your project -> gradle -> refresh... This last action is good to remember since it's the way to update your Alchemist to the latest version.

Note that Alchemist has no release at the moment. We will update that wiki page when it will be ready for a release.