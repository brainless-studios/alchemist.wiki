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