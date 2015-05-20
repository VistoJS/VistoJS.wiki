The Visto framework provides the ability to show a loading screen. This loading screen can be shown during operations which take a long time: 

	import visto = require("libs/visto");

	visto.showLoading();
	setTimeout(function() {
		visto.hideLoading();
	}, 10000);
	
It is important to always call `hideLoading()` for each `showLoading()` call. 

## Change the look of the loading screen

It is possible to change the look of the loading screen. This can be done by replacing the createLoadingElement method of the Visto object. Simply replace the method in the app.js file before calling navigateTo or restorePages. 

The default implementation: 

	visto.createLoadingElement = function () {
	    var element = $(document.createElement("div"));
	    element.addClass("ui-widget-overlay ui-front");
	    element.html("<div style='text-align: center; color: white'>" +
	        "<img src='Content/Images/loading.gif' style='border: 0; margin-top: 150px' /></div>");
	    return element;
	};