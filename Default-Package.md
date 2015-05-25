The default package is called `app`. The default package can be changed in the options provided to the `visto.initialize()` method which is called in the `app.ts` file: 

    import visto = require("libs/visto");
    
    visto.initialize(<visto.IVistoOptions>{
        defaultView: "MainPage",
        defaultPackage: "myPackage",
        supportedLanguages: ["en", "de"]
    });

See also [[package|Packages]]. 