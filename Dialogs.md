To show a dialog contained in the same package, simply call the dialog method on the Visto object: 

	import visto = require("libs/visto");
	import package = module("module");
	
	visto.dialog(package, "MySampleDialog");

Methods: 
- visto.dialog(viewName, parameters, dialogOptions, closed, loaded) 
	- To use this method, the dialog method must be defined on the JQuery object. For example, the JQuery UI library provides this implementation. 
	- The viewName and parameters are directly passed to the visto.view method 
	- The dialogOptions parameter is directly passed to the JQuery dialog method

It is possible to implement the  event method initializeDialog(options) on the view or view model to modify these options in the view's code. This way the dialog can be better encapsulated (e.g. the buttons are created in the view, not from the caller). 

	initializeDialog(options: JQueryUI.DialogOptions) {
		...
	}
