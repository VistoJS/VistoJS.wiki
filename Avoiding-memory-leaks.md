To avoid memory leaks, follow these recommendations: 

- Release all references and destroy all allocated resources (like JQuery widgets) in the `destroy()` [[event method|Event Methods]] of the view or view model class. 
- Use the view or view model's `subscribe()` method to securely subscribe to Knockout observables. This way the subscription is automatically disposed when the view is destroyed (handled by the framework). 

        export class MyViewModel extends visto.ViewModelBase {
            initialize() {
                this.firstName = ko.observable("");
                this.subscribe(this.firstName, (newValue: string) => {
                    // TODO: Add your code here
                });
            }
        }
