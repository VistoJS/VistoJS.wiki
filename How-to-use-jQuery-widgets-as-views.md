JQuery widgets cannot be directly used as views. The simplest way to use them is by initializing them in the view's "code-behind": 

	export class SampleView extends visto.ViewBase {
		loaded() {
			this.getElement("#myDiv").accordion({ heightStyle: "content" }); 
		}
		...
	}

However, if you want to use widgets as views - with two-way bindings and for example in KnockoutJS foreach bindings and with translations - you have to implement a view wrapper around them. The following code shows an example of a view wrapper for the JQuery color picker Spectrum (http://bgrins.github.io/spectrum) (as TypeScript code): 

views/ColorPicker.html

	<input type="text" id="vId_picker" />

The view has two two-way parameters: "color" and "enable". 

views/ColorPicker.ts (view "code-behind", generates "views/ColorPicker.js")

	import visto = module("libs/visto");
	
	export class ColorPicker extends visto.ViewBase {
		color: KnockoutObservable<string>;
		enable: KnockoutObservable<boolean>;
		
		initialize(parameters: visto.Parameters) {
			this.color = this.parameters.getObservableString("color");
			this.enable = this.parameters.getObservableBoolean("enable", true);
			
			this.subscribe(this.color, color => {
				(<any>this.getElement("#picker")).spectrum("set", color);
			});
	
			this.subscribe(this.enable, enable => {
				(<any>this.getElement("#picker")).
					spectrum(enable ? "enable" : "disable");
			});
		}
	
		onLoaded() {
			(<any>this.getElement("#picker")).spectrum({
				showInput: true,
				showButtons: false,
				showInitial: true,
				disabled: !this.enable(), 
				color: this.color(), 
				change: (color) => { this.color(color.toHexString()); }
			});
		}
	}

The view can now be used as expected: 

	vs-color-picker color="{selectedColor}" />

In the sample color, the variable `selectedColor` is an observable of type `string`. 