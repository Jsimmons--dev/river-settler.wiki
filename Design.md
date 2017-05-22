# The User Interface system
The project uses the concept of a UI as a separate page that has it's own template and functionality.

All of the setup and navigation between UIs is handled in public/js/ui/ui.js


## UI
A UI contains the template for a UI view as well as wires up and functionality exposed in the controller to elements in the template.

For example the Start UI contains the template (such as buttons) for the Start Menu.

## Controller
Each UI has an associated Controller that implements and non-graphic functionality.

For example the Start Controller has methods such as navigateToOptionsView that is wired to the Options button in the Start UI.

The code that forms the base of the UI/Controller system can be found in the following files:
+ public/js/controllers/BaseController.js
+ public/js/ui/BaseUI.js

## Lifecycle system
All Controllers can implement certain methods that will be called when their corresponding event is fired. A simple example being the OnVisit method that a controller can implement that is fired every time that controller's UI is navigated to.

The code that handles the Lifecycle system is in a class found at public/js/lifecycle/LifecycleManager.js