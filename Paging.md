The framework provides paging methods to implement a stack-based paging model like in Windows Phone or Windows 8. The paging implementation automatically adds navigation hash-tags to the browser to handle the user's back-key-presses correctly. 

Methods: 

- visto.navigateTo(fullViewName, parameters, completed) 
    - Navigates on the body HTML element as frame (see `visto.view(...)` method for parameters) 
    - The viewName can be a single string (view name of the package "app") or an array with the package and the view name (e.g. `["myPackage", "myViewName"]`). You should use the imported module as package name for views in the same [[package|Package]]. 
    - This method uses the body element as the navigation container. 
- $(...).navigateTo(...) 
    - Same as visto.navigateTo but using the selected DOM element as navigation frame. 
- visto.navigateBack(completed) 
    - Navigate to the previous page (in the global page stack)
- visto.navigateHome(completed) 
    - Navigate to the first page (in the global page stack)

