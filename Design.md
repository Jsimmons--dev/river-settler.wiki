# The User Interface system
The project uses the concept of a UI as a separate page that has it's own template and functionality.

All of the setup and navigation between UIs is handled in public/js/ui/ui.js

## Routing
The ui.js file implements a basic routing system. The backbone of the system is a root HTMLElement that takes up 100% of the screen width and height. An HTMLElement is created for each UI and is appended to the root element and the height and width are set to 100% of the parent. All that is done by the router is a switching of the css property 'display'. The current UI has a display set to 'block' while all other UIs are set to 'none'. The changeUI method simply swaps the css display property on the current UI to 'none' and to 'block' for the new UI.

### history
There is a basic history system for the UI which is implemented as a stack of previous views. Using the navigate function in the ui.js file will change the UI and push the view that you were on to it's stack. The navigateBack function will pop the previous view off of the stack and swap the UI to that.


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

Currently, only the ui.js files communicates with the Lifecycle Manager and only OnLanding and OnVisit are implemented.

The code that handles the Lifecycle system is in a class found at public/js/lifecycle/LifecycleManager.js

## Example of adding a Controller and UI

sample Controller

```js
import * as ui from "../ui/ui";
import {Controller} from './Controller';

export class SimpleController extends Controller {

    constructor(){
        super();

        this.swapToOptionsView = () => {
            ui.navigate('options');
        };
    }

    OnLanding(){
        console.log('first visit!');
    }

    OnVisit(){
        console.log('visiting!');
    }
}
```

sample UI

```js
import {BaseUI} from './BaseUI';

export class SimpleUI extends BaseUI{
    
    constructor(controller, uiRoot){
        super();
        this.controller = controller;
       
        let optionsEle = document.createElement('a');
        optionsEle.className = "btn waves-effect waves-light";
        optionsEle.appendChild(document.createTextNode("Options"));
        optionsEle.addEventListener('click',this.controller.fadeToOptions);

        uiRoot.appendChild(optionsEle);
    }
}
```

+ add a string 'simple' to the routes array in views/routes.js
+ import your controller in the controllers/ControllerFactory file:
```js
import {SimpleController} from './SimpleController';
```

+ instantiate your controller in controllers/ControllerFactory in the instanceMap as
```js
'simple': new SimpleController()
```

+ import your UI in the ui/UiFactory.js file:
```js 
import {SimpleUI} from './SimpleUI';
```
+ add your UI name to the uiMap:
```js 
'simple': SimpleUI
```

now you could navigate to your new UI by changing where the options button leads to in the StartController.
```js
        this.swapToOptionsView = () => {
            ui.navigate('simple');
        };
```