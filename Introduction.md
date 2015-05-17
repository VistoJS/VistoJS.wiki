This tutorial explains the framework using a sample application with a [[package|Package]] "myPackage" which contains a sample view "SampleView". The directory structure of this sample application looks as follows: 

- **index.html:** The entry page which loads the rest of the application
- **Scripts**
    - **app.ts:** The application entry TypeScript file. 
    - **libs:** Contains the Visto JavaScript Library, KnockoutJS, JQuery and other libraries
    - **app:** The application default package
    - **myPackage**: Sample package for this introduction
        - **languages:** Contains JSON files for each language 
        - **viewModels:** Directory which contains the view models
            - **SampleViewModel.ts (optional):** The view model for the view: The view's HTML is bound to this view model using KnockoutJS bindings
        - **views**: Directory which contains the views (HTML and "code-behind")
            - **SampleView.ts (optional):** The "code-behind" of the view
            - **SampleView.html:** The appearance of the view defined as HTML

In the file "app.ts" the application is initialized and the framework is instructed to navigate to the first page. Each view can be used as page, the only difference is that a page supports more [[event methods|Event Methods]]. The next chapter shows how to develop a new view. Read the chapter [[paging|Paging]] for more information about pages.

### View HTML
First, let's have a look at the view's HTML declaration - the file **views/SampleView.html**: 

    <div>
        <# -- Bindings to view model -->
        <div>Firstname: <span data-bind="firstName"></span></div>
        <div>Lastname: <span data-bind="lastName"></span></div>
        
        <# -- Load other view (passing const value and observable as parameters) -->
        <vs-other-view observable-param="{lastName}" />
        
        <# -- Define HTML element with ID
        (vId is automatically replaced by the view instance ID) -->
        <div id="vId_myDiv"></div>
    </div>

As you can see in the HTML, it is possible to bind variables to the UI and instantiate other views declaratively using [[custom tags|Custom Tags]]. See [[View HTML|View_HTML]] for more information. 

### View Model
All bindable variables are declared and instantiated in the view model using KnockoutJS observables. Following the view model **viewModels/SampleViewModel.ts** written in TypeScript: 

    import visto = module("libs/Visto");
    import ns = module("../views/SampleView");

    export class SampleViewModel extends visto.VistoDialog<ns.SampleView>  {
        firstName = ko.observable<string>();
        lastName = ko.observable<string>();

        initialize() {
            var param = this.parameters.getValue("param"); // read passed parameter
        }
    }

The view's parameters which are passed from the view creator can be read using the view's or view model's "parameters" property: 

    var constParam = this.parameters.getValue("constParam"); // like a one-time binding
    var observableParam = this.parameters.getObservable("observableParam"); // like a two-way binding

By calling **getObservable** or **getObservableArray** it is possible to pass an observable from the outer view into the sub view and let the sub view "write values back" to the outer view by modifying the observable (two-way binding). 

Check out the page [[view model|View model]] for more information. 

### View "code-behind"
If needed, it is possible to implement a "code-behind" class for the view in the **views/SampleView.ts** file. All code which directly interacts with the HTML DOM (e.g. JQuery widget creation, etc.) should be placed in this class. 

    import visto = module("libs/Visto");
    import ns = module("../viewModels/SampleViewModel");

    export class SampleView extends visto.VistoDialog<ns.SampleViewModel>  {
        loaded() {
            // TODO
            var vm = this.viewModel; // view model is fully typed
            var myDiv = this.getElement("myDiv");
        }
    }

See [[View|View]] for more information. 

### Paging
The Visto library supports paging and navigation: It is possible to define a DIV element as page frame and navigate forward and backward between page views in this DIV element. It is even possible to implement **onNavigatedTo**, **onNavigatedFrom** and other [[event methods|Event Methods]] on views and view models which are automatically called by the framework. 

The following code shows how to navigate to the first page in the body HTML element (full page navigation):

    import visto = module("libs/Visto");
    import package = module("module");

    ...

    visto.navigate(package, "MainPage");

To load the sample view as the entry page, the following code can be used in **app.ts**:
    
    import visto = require("libs/visto");
    
    visto.initialize("myPackage:MainPage", ["en", "de"]);

See [[Paging|Paging]] for more information. 

### Internationalization
The Visto JavaScript Library supports the implementation of multilingual applications. To translate an element you can simply use the **data-translate** attribute. The attributes define a key which is looked up in the JSON file from the "languages" directory for the current language and package: 

    <div data-translate="labelSample"></div>

Because the mechanism also works with KnockoutJS observables, the language can be changed and the whole user interface is immediately changed to the new language. Additionally, it is also possible to programmatically read language strings. Check out the page [[internationalization|Internationalization]] for more information.