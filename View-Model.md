The model contains variables and methods which are bound to from the view's HTML. The view model should only contain business logic and no GUI logic. All GUI logic should be done using either bindings or in the  view "code-behind" class. 

## The view model class

Every view model must implement `VistoViewModel`: 

    import visto = import("libs/visto");
    export class MyViewModel extends visto.VistoViewModel {
        ....
    }

Methods on `VistoViewModel` 

- [[Event methods|Event Methods]]
- subscribe(observable, callback) 
    - Subscribes the callback on the observable and adds the subscription to the disposables array 
    - registers a changed callback on the observable. the view model holds a reference to the subscription and closes it on destroy... 
    - See also [[Avoiding memory leaks]]


Properties on `VistoViewModel` 
- view 
    - Reference to the [[view|View]] object. This property should not be used as it creates a high coupling with the view which is against the MVVM pattern. 
- parameters 
    - Used to access the view's parameters (see [[view parameters|View Parameters]])