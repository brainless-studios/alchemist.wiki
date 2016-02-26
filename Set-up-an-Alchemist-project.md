Alchemist works as an API, but it is used as a library. This allow you to work with your favorite environnement and usual project structure.

Alchemist only needs to be added as a dependency to your Java 8 project. For this, Gradle makes things easy.

First of all, you will need the Gradle plugin : for [NetBeans](http://plugins.netbeans.org/plugin/44510/gradle-support), for [Eclipse](https://marketplace.eclipse.org/content/gradle-integration-eclipse-0), for [IntelliJ IDEA](https://www.jetbrains.com/idea/help/gradle.html), etc.

Then, clone this [empty project template](https://github.com/brainless-studios/alchemistProjectTemplate) ! Obviously, you might fork it to your own github account.

Since Alchemist is still under heavy developpement, you will have to call gradle refresh frenquently.

#want to do it yourself?

 * create a new gradle project,

 * in the root directory of your new project, you have a file named build.gradle. Add the two lines above : 

        repositories {
            ... 
	    maven { url 'http://updates.jmonkeyengine.org/maven' }
            maven { url "https://jitpack.io" }
            ...
        }

        dependencies {
            ...
            compile fileTree(dir: 'lib', include: ['*.jar'])
            compile 'com.github.brainless-studios:alchemist:-SNAPSHOT'
            ...
        }

        // to update Alchemist dependency at each gradle refresh
        configurations.all {
            resolutionStrategy.cacheChangingModulesFor 0, 'seconds'
        }

 * Create an assets/data/blueprints empty directory in your project

 * Create a main class like this one

	public class myApplication extends Alchemist {
		
		public static void main(String[] args) {
			launch(args);
		}
		
		@Override
		protected void onIntialize() {
			... your code here.
		}
	}

Finaly, refresh gradle dependancies by right clicking on your project -> gradle -> refresh... This last action is good to remember since it's the way to update your Alchemist to the latest version.

Note that Alchemist has no release at the moment. We will update that wiki page when it will be ready for a release.