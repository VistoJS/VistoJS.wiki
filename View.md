Base classes: `View<TViewModel>`, `ViewBase`, `Page<TViewModel>`, `PageBase`, `Dialog<TViewModel>`, `DialogBase`

The view "code-behind" class is used for code which directly interacts with the HTML DOM. In contrast to the view model, the view "code-behind" class should contain the methods which are highly coupled to the HTML DOM. Use this class to directly interact with HTML elements, for example to instantiate JQuery widgets, update element sizes, etc. 

## The view class

Each view class must extend the `VistoViewBase` base class: 

    import visto = require("libs/visto");

    export MyView extends visto.VistoViewBase {
        ...
    }

If you need access to the view's view model, you can extend `VistoView` and specify the view model type: 

    import visto = require("libs/visto");
    import vm = require("../viewModels/MyViewModel");

    export MyView extends visto.VistoView<vm.MyViewModel> {
        initialize() {
            var vm = this.viewModel;
        }
    }

**Methods of the base class**

- [[Event methods|Event Methods]]
- getElement(selector: string): JQuery
    - Performs a JQuery select and replaces "vId_" placeholders if necessary. Do not directly use JQuery selectors to select a HTML element by ID as they do not support multiple view instances (more information below). 
- getElementById(id: string): JQuery
    - Gets a HTML element by ID and resolves "vId_" placeholders

**Properties of the base class**
 
- viewId 
    - ID of the view (vId) 
- parameters 
    - Used to access the view's parameters (see [[view parameters|View Parameters]])
- viewModel (only available when extending `VistoView` with a view model type)
    - Reference to the associated  view model
- dialog 
    - JQuery object with DOM element

## Instantiate views

### In HTML

A view can be created using [[custom tags|Custom Tags]]: 

    <vs-sample-view param1="1" param2="test" />

To load a view from another package, specify the package with the `package` attribute: 

    <vs-other-sample-view package="otherSamplePackage" />

### In code

To create a view programmatically, you can use the "view" JQuery method. The view is created "into" the HTML element selected by JQuery: 

    $("myElement").view("SampleView", { param1: 1, param2: 'test' } );

However you should never use a JQuery selector above to select an element by ID but the `getElement()` method (see below). 

**Important:** The code above always looks up the view in the [[default package]] because the "view" method does not know the current package. It is recommended to always use the "module" import as the first name parameter to avoid package problems (as described on the [[package]] page). This way it is possible to rename a package and the views are still found. 

## Support for multiple view instances

To avoid problems with multiple view instances you should never use the JQuery selector to select an element by ID. Always use the `getElement()` method of the view class to select an element. The HTML element's ID has to start with `vId_` which is automatically replaced with the view instance's ID. This way it is possible to create multiple view instances from the same type which contains HTML elements with the same IDs. 

    <div>
    	<div id="vId_myDiv"></div>
    </div>

To load the element in the view "code-behind" class, use the `getElement()` method: 

    var element = this.getElement("myDiv").view("SampleView", { param1: 1, param2: 'test' });

See [[view HTML|View HTML]]. 
