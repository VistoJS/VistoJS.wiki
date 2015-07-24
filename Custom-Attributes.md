The framework knows the following custom attributes: 

- `vs-id`: 
    - Gets converted to an `id` attribute which is globally unique. The element can then be retrieved using the view's `getViewElement()` method. See [[view HTML]] for more information. 
- `vs-translate` (same as `data-translate`)
    - Sets the inner HTML of the element to the translated string from the current package. 
- `vs-bind` (same as `data-bind`)
    - `vs-bind` and `data-bind` should not be used directly. Use custom `vs-*` tags instead as described below. 
- `vs-*`
    - All other `vs-*` attributes are used to define a KnockoutJS bindings. Check out the [KnockoutJS documentation](http://knockoutjs.com/documentation/introduction.html) for more information. 
    - Attributes with dashes are converted into camel case with a lower case first character. 

Samples: 
      
    <input vs-value="{selectedText}" vs-value-update="afterkeydown" />
    <div vs-text="{myText}" vs-foo="myStaticText" enabled="{true}" />
    <select vs-options="{items}" vs-options-caption="{$root.getString('labelSelection')}" />

Output: 

    <input data-bind="value: selectedText, valueUpdate: 'afterkeydown'" />
    <div data-bind="{text: myText, foo: 'myStaticText', enabled: true}" />
    <select data-bind="options: items, optionsCaption: $root.getString('labelSelection')" />

Also see [[Custom Tags]].