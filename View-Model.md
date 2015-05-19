Each view can only have one view model class. The view model class is an abstract representation of the view and contains observable variables and methods. These variables and methods are bound to the view's HTML code using bindings so that the UI is automatically updated. The view model should only contain business logic and no UI logic. All UI logic should be implemented using either bindings or in the [[view "code-behind"|View]] class. 

## The view model class

Every view model must extend the class `ViewModel`: 

    import visto = import("libs/visto");
    export class MyViewModel extends visto.ViewModel {
        ....
    }

**Methods provided by the `ViewModel` base class:**

- [[Event methods|Event Methods]]
- subscribe(observable, callback) 
    - Subscribes the callback on the observable and adds the subscription to the disposables array 
    - registers a changed callback on the observable. the view model holds a reference to the subscription and closes it on destroy... 
    - See also [[Avoiding memory leaks]]

**Properties provided by the `ViewModel` base class:**
- view 
    - Reference to the [[view|View]] object. This property should not be used as it creates a high coupling with the view which is against the MVVM pattern. 
- parameters 
    - Used to access the view's parameters (see [[view parameters|View Parameters]])