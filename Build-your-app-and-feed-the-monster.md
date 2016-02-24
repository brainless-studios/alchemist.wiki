Here is the typical entry point for an Alchemist application : 

	public class myApplication extends Alchemist {
		
		public static void main(String[] args) {
			launch(args);
		}
		
		@Override
		protected void onIntialize() {
			... your code here.
		}
	}

That will launch an empty editor, with only built in components. From that point, you will have to feed Alchmist with three things : 

* [components](#components)
* [processors](#processors)
* a scene input listener for the preview time



***

#components
These class are pure data with a very specific shape. Look at the [built-in Naming componnent](https://github.com/brainless-studios/alchemist/blob/master/src/main/java/model/ECS/builtInComponent/Naming.java#L1) : 

	public class Naming implements EntityComponent {
		private final String name;
		
		/**
		 * Default constructor, used only in the editor when adding an empty component.
		 */
		public Naming() {
			name = "Unnamed";
		}
		
		public Naming(@JsonProperty("name")String name) {
			this.name = name;
		}
	
		public String getName() {
			return name;
		}
	}

A component implements the EntityComponent interface and stores primitive and very standard values only (int, double, string, list, map...). It includes : 

 - a default constructor that is mandatory for Alchemist to create an empty version
 - a parametrized constructor that is mandatory for the component to be deserialized (with Jackson syntax)
 - getters for each field.

In a future version, components will also include annotation to control their presentation in the inspector.

It is allowed to store more complex data but since Alchemist don't know it, it won't be shown at edit time. For generic data like the built-in ColorData, Alchemist can be enhanced with specific PropertyEditor like [this one](https://github.com/brainless-studios/alchemist/blob/master/src/main/java/view/tab/inspector/customControl/propertyEditor/ColorDataEditor.java#L1) by pull request. For more project-centric data, you will be able to plug your own component editor to Alchemist (missing feature).

##injection into Alchemist
Nothing to do. Alchemist scans the project classes to find your components.

##about immutability
You may have noticed that component's fields are always _final_ in Alchemist. It is considered a best practice to have immutable components but it is not mandatory.

Pros : 
 - the editor and the entity engine know every data change, because change a data means create a new component.
 - serialization is consistent, no clone is needed.

Cons : 
 - some code may become uselessly heavy.
 - please tell me !

##note about future devloppements
If you respect the encouraged way, you will find components writting laborious. We plan to create a component editor ([#2](https://github.com/brainless-studios/alchemist/issues/2)) and help is welcomed.


#processors