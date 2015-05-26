JQuery widgets cannot be directly used as views. The simplest way to initialize widgets in the [[view's "code-behind"|view]] class: 

	export class MySampleView extends visto.ViewBase {
		onLoaded() {
			this.getElement("#myDiv").accordion({ heightStyle: "content" }); 
		}
		
		...
	}

However, if you want to use widgets as "native" VistoJS views (for example with two-way bindings, with translations or in KnockoutJS foreach bindings) you have to implement a view wrapper around them. The following code shows an example of a view wrapper for the JQuery Spectrum color picker (http://bgrins.github.io/spectrum). 

The needed [[view HTML]] in `ColorPicker.html` is very simple: 

	<input type="text" id="vId_picker" />

The view will have two [[bindable|Bindings]] parameters: 

- color (string, two-way): The selected color
- enable (boolean, one-way): Value indicating whether the input control is enabled

The view "code-behind" class `ColorPicker.ts` looks as follows: 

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

The view can now be instantiated in another view using a [[custom tag|Custom Tags]]: 

	<vs-color-picker color="{selectedColor}" />