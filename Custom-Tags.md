To load another view, you can use the custom tags provided by the framework: 

    <vs-my-view package="myPackage" label="MyLabel" value="{myValue}" />

The tag name represents the name of the view, written using dashes instead of camel case. The framework translates this tag to the following code: 

    <div data-bind="{ name = 'myPackage:myView', label = 'MyLabel', value = myValue }" />
    
If no package attribute is defined, then the same package as the parent view is used. Attribute values are wrapped with `'` so that they are treated as strings. If you want to define a binding, a computed value or any JavaScript expression, surround the expression with `{` and `}`. If the content is a "complex" expression, it is automatically wrapped with `ko.computed(...)` so that changes can be observed: 

    <vs-my-view label="{firstName() + ' ' lastName()}" />
    
Because the `label` attribute contains a computed value, its content is translated to a KnockoutJS computable:

    <div data-bind="{ label = ko.computed(firstName() + ' ' lastName()) }" />