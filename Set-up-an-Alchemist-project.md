Alchemist works as an API, but it is used as a library. This allow you to work with your favorite environnement and usual project structure.

Alchemist only needs to be added as a dependency to your Java 8 project. For this, Gradle makes things easy.

* _**first step :**_ install your Gradle plugin : for [NetBeans](http://plugins.netbeans.org/plugin/44510/gradle-support), for [Eclipse](https://marketplace.eclipse.org/content/gradle-integration-eclipse-0), for [IntelliJ IDEA](https://www.jetbrains.com/idea/help/gradle.html), etc.

* _**second step :**_ clone this [empty project template](https://github.com/brainless-studios/alchemistProjectTemplate) ! Obviously, you might begin by forking it to your own github account.

That's it. Alchmist is ready. Now it's time to [feed the monster](https://github.com/brainless-studios/alchemist/wiki/Build-your-app-and-feed-the-monster) !

>Since Alchemist is still under heavy developpement, you will have to call gradle refresh frenquently.

#want to do it yourself?

 * create a new gradle project,

 * in the root directory of your new project, you have a file named build.gradle. Include the those lines : 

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

 * Create an assets/data/blueprints empty directory in your project (temporary issue [#6](https://github.com/brainless-studios/alchemist/issues/6))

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