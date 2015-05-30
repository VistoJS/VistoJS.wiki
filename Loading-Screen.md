The Visto framework provides the ability to show a loading screen. This loading screen can be shown during operations which take a long time: 

	import visto = require("libs/visto");

	visto.showLoadingScreen();
	setTimeout(function() {
		visto.hideLoadingScreen();
	}, 10000);
	
It is important to always call `hideLoadingScreen()` for each `showLoadingScreen()` call. 

## Change the look of the loading screen

TODO