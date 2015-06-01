Class: `Parameters`

The parameters class provides access to a view's parameters: 

    var myParameter = this.parameters.getString("myParameter", "myDefaultValue");

The parameters can be set using attributes on [[custom tags]]. These attributes may be simple values or [[bindings]] to observable values in the view model. 

   <vs-my-view my-parameter="myValue" />

**Methods on the `Parameters` class:**

- getString(), getObservableString()
- getNumber(), getObservableNumber()
- getBoolean(), getObservableBoolean()
- getObject<TObject>(), getObservableObject<TObject>()
- getObservableArray<TItem>()