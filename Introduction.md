This tutorial explains the framework using an imaginary sample application. The application's main views are located in the [[package|Package]] "myPackage". The introduction explains the framework on the sample view "SampleView". The directory structure of the application looks as follows: 

- **index.html:** The entry page which loads the rest of the application
- **Scripts**
    - **app.ts:** The application entry TypeScript file where the application is initialized.  
    - **libs:** The directory containing the Visto JavaScript Library, KnockoutJS, JQuery and other libraries. 
    - **app:** The application's default package (not used in the sample application). 
    - **myPackage**: Sample package for this introduction
        - **languages:** Contains JSON files for each language 
        - **viewModels:** Directory which contains the view models
            - **SampleViewModel.ts (optional):** The view model for the view: The view's HTML is bound to this view model using KnockoutJS [[bindings|Bindings]]
        - **views**: Directory which contains the views (HTML and "code-behind")
            - **SampleView.ts (optional):** The "code-behind" of the view
            - **SampleView.html:** The appearance of the view defined as HTML

In the file "app.ts" the application is initialized and the framework is instructed to navigate to the first page. Each view can be used as page, the only difference is that a page supports more [[event methods|Event Methods]]. Read the chapter [[paging|Paging]] for more information about pages.

The following chapters show how the view `SampleView` has been developed. 

### View HTML
First, let's have a look at the view's HTML declaration which can be found in the file **views/SampleView.html**: 

    <div>
        <!-- Bindings to view model -->
        <div>Firstname: <span vs-bind="firstName"></span></div>
        <div>Lastname: <span vs-bind="lastName"></span></div>
        
        <!-- Load other view (passing const value and observable as parameters) -->
        <vs-other-view initial-count="5" last-name="{lastName}" />
        
        <!-- Define HTML element with ID -->
        <div vs-id="myDiv"></div>
    </div>

As you can see in the HTML code, it is possible to bind variables to the UI and instantiate other views declaratively using [[custom tags|Custom Tags]]. The `vs-bind` attribute is the same attribute as the `data-bind` attribute known from KnockoutJS; just renamed to match the framework's naming style.

Check out [[view HTML|View HTML]] for more information. 

### View Model
All bindable variables (a.k.a KnockoutJS observables) are declared and instantiated in the view model. Following the view model **viewModels/SampleViewModel.ts**: 

    import visto = module("libs/Visto");
    import view = module("../views/SampleView");

    export class SampleViewModel extends visto.VistoDialog<view.SampleView>  {
        firstName = ko.observable<string>();
        lastName = ko.observable<string>();

        initialize() {
            // read one-time parameter
            var initialCount = this.parameters.getNumber("initialCount");
            
            // read observable parameter
            this.lastName = this.parameters.getObservableString("lastName"); 
        }
    }

As you can see, the view's parameters which are passed from the view creator can be read using the view's or view model's "parameters" property. By calling **getObservable** or **getObservableArray** it is possible to pass an observable from the outer view into the sub view and let the sub view react to changes (one-way binding) or write values back by modifying the observable (two-way binding). 

Check out the page [[view model|View model]] and [[bindings|Bindings]] for more information. 

### View "code-behind"
If needed, it is possible to implement a "code-behind" class for the view. In our sample, a view "code-behind" can be found in the **views/SampleView.ts** file. All code which directly interacts with the HTML DOM (e.g. JQuery widget creation, etc.) should be placed in this class: 

    import visto = module("libs/Visto");
    import ns = module("../viewModels/SampleViewModel");

    export class SampleView extends visto.VistoDialog<ns.SampleViewModel>  {
        loaded() {
            // access correctly typed view model 
            var vm = this.viewModel; 
            
            // get child element
            var element = this.getViewElement("myDiv");
        }
    }

Check out [[view|View]] for more information. 

### Paging
The Visto library supports [[paging|Paging]] and navigation: It is possible to define a DIV element as page frame and navigate forward and backward between page views in this DIV element. It is even possible to implement **onNavigatedTo**, **onNavigatedFrom** and other [[event methods|Event Methods]] on views and view models which are automatically called by the framework. 

The following code shows how to navigate to the first page in the body HTML element (full page navigation):

    import visto = module("libs/Visto");
    import package = module("module");

    ...

    visto.navigate(package, "MainPage");

To load the `SampleView` as the entry page, use the following initialization code in the **app.ts** file:
    
    import visto = require("libs/visto");
    
    visto.initialize(<visto.IVistoOptions>{
        defaultView: "myPackage:MainPage",
        supportedLanguages: ["en", "de"]
    });

### Internationalization

The Visto JavaScript Library supports the implementation of multilingual applications. To translate an element you can simply use the `vs-translate` attribute. The attributes define a key which is looked up in a language JSON file. These langauge files can be found in the "languages" directory of view's package: 

    <div vs-translate="labelSample"></div>

Because the mechanism internally uses KnockoutJS observables, the language can be changed and the whole user interface is immediately updated. Additionally, it is possible to programmatically read language strings. Check out the [[internationalization|Internationalization]] page for more information.