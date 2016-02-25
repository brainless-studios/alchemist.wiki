Alchemist works as an API, but it is used as a library. This allow you to work with your favorite environnement and usual project structure.

Alchemist only needs to be added as a dependency to your Java 8 project. For this, Gradle makes things easy.

First of all, you will need the Gradle plugin : for [NetBeans](http://plugins.netbeans.org/plugin/44510/gradle-support), for [Eclipse](https://marketplace.eclipse.org/content/gradle-integration-eclipse-0), for [IntelliJ IDEA](https://www.jetbrains.com/idea/help/gradle.html), etc.



_Step 2_ - create a new gradle project

_Step 3_ - in the root directory of your new project, you have a file named build.gradle. Add the two lines above : 

        repositories {
            ... 
            maven { url "https://jitpack.io" }
            ...
        }

        dependencies {
            ...
            compile 'com.github.brainless-studios:alchemist:-SNAPSHOT'
            ...
        }

Finaly, refresh gradle dependancies by right clicking on your project -> gradle -> refresh... This last action is good to remember since it's the way to update your Alchemist to the latest version.

Note that Alchemist has no release at the moment. We will update that wiki page when it will be ready for a release.