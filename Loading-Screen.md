The Visto framework provides the ability to show a loading screen for operations which take a long time: 

	import visto = require("libs/visto");

	visto.showLoadingScreen();
	setTimeout(function() {
		visto.hideLoadingScreen();
	}, 10000);
	
It is important to always call `hideLoadingScreen()` for each `showLoadingScreen()` call because the framework internally uses a counter to correctly handle parallel operations. 

## Change the look of the loading screen

TODO