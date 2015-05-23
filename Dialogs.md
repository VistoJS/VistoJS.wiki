To show a modal dialog which is located in the same package, simply call the `showDialog()` method on the Visto object: 

	import visto = require("libs/visto");
	import package = module("module");
	
	visto.showDialog(package, "MySampleDialog");