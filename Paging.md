The framework provides paging methods to implement a stack-based paging model like in Windows Phone or Windows 8. The paging implementation automatically adds navigation hash-tags to the browser to handle the user's back-key presses correctly. 

**Methods:**

- visto.navigateTo(fullViewName, parameters, completed) 
- visto.navigateTo(package, viewName, parameters, completed) 
    - Navigates to another page. 
    - The `fullViewName` parameter is of the form `myViewName` or `myPackageName:myViewName`. If no [[package|Package]] is specified, the view is looked up in the [[default package|Default Package]]. To reference views in the same package, you should use the imported package as first parameter: 

            import visto = module("libs/visto");
            import package = module("module");
            ...
            visto.navigateTo(package, "myViewName", ...);

    - The method uses the body element as the navigation container. 
- $(...).navigateTo(...) 
    - Same as visto.navigateTo but using the selected DOM element as navigation frame. 
- visto.navigateBack(completed) 
    - Navigate to the previous page (in the global page stack)
- visto.navigateHome(completed) 
    - Navigate to the first page (in the global page stack)

