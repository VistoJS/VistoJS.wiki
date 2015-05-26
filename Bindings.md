The framework uses KnockoutJS for one-way and two-way bindings. Check out the [KnockoutJS documentation](http://knockoutjs.com/documentation/introduction.html) for more information about how to use and bind to observables. 

## One-time values

A value which is evaluated only once when the view is initialized or loaded. 

Declaration in custom tag: 

    <vs-my-view label="MyLabel" />
    
Access the value in the view model: 

    label: string; 

    initialize() {
        this.label = this.parameters.getString("label", "myDefaultValue");
    }

## One-way bindings

The value provided by a one-way binding can be updated by the view's client and the view is notified of the change. 

Declaration in custom tag where `myLabel` must be an observable defined on the view's view model: 

    <vs-my-view label="{myLabel}" />
    
Access the value in the view model and register for change event: 

    label: KnockoutObservable<string>;

    initialize() {
        this.label = this.parameters.getObservableString("label", "myDefaultValue");
        this.subscribe(this.label, () => {
            // TODO: Handle label value change
        });
    }

Of course, the observable can be used for more bindings inside the view. This way it is not necessary to use the `subscribe()` method. 
    
## Two-way bindings

A two-way binding is declared and accessed in the same as a one-way binding. The only difference is that the view writes values back: 

    label: KnockoutObservable<string>;
    
    initialize() {
        this.label = this.parameters.getObservableString("label", "myDefaultValue");

        ...        
        this.label("newValue"); // Write value back
    }