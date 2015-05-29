The Visto framework provides the ability to show a loading screen. This loading screen can be shown during operations which take a long time: 

	import visto = require("libs/visto");

	visto.showLoadingScreen();
	setTimeout(function() {
		visto.hideLoadingScreen();
	}, 10000);
	
It is important to always call `hideLoadingScreen()` for each `showLoadingScreen()` call. 

## Change the look of the loading screen

It is possible to change the look of the loading screen. This can be done by replacing the `createLoadingElement()` method of the Visto object. Simply replace the method in the `app.ts` file before calling `visto.initialize()`. 

The default implementation: 

	visto.createLoadingElement = function () {
	    return $("<div class=\"loading-screen\"><img src=\"Content/Images/loading.gif\" class=\"loading-screen-image\" alt=\"Loading...\" /></div>");
	};