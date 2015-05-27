To show a modal dialog which is located in the same package, simply call the `showDialog()` method of the Visto object: 

	import visto = require("libs/visto");
	import package = module("module");
	
	visto.showDialog(package, "MySampleDialog");

The framework automatically supports Bootstrap and jQuery UI dialogs. 

TODO: Show how to use another dialog framework than Bootstrap or jQuery UI. 