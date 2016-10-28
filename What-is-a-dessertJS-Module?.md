# dessertJS Modules

*Understanding Scoping Principles in dessertJS*

Modules in dessertJS are the parent scope of dessertJS controllers. Modules can house multiple controllers, or only one, depending the use case. There's no limitation to the size of a module scope in dessertJS. Modules are designed to encourage separation of common functionality into a specific module. The encourage code reuse, and make it easy to separate out your controllers into similar areas.

An example of where you could use a module to house multiple controllers is in the case of authentication. It makes sense that you would create an authentication module, and keep all of your controllers related to authentication there. We can take a look at what that might look like from a JavaScript implementation.

```javascript
(function() {
  "use strict";
  
  define([
    "dessert.common",
    "jquery"
  ], function sampleApp(dessert, $) {
    var app = dessert.app("sample", function() {
      this.src = "./views/"; //Where are your views stored?
      this.templates = "./templates/"; //Where are your templates stored?
    });
    
    var authModule = app.module("authentication");

    authoModule.controller("loginController", function() {
      var _view;
      var that = this;
      
      //Set the controller's scope.
      //$scope gives us more than just the view.
      this.scope = function($scope) {
        _view = $scope.view;
      };

      this.isAsync = true; //The controller is loaded asynchronously...
      //Initialize the controller
      this.init = function() {
         $
         .get("./url/url.html")
         .then(function(data) {
           //Do something here...
         })
         .fail(function(xhr) {
           //Handle errors here...   
         })
         .always(function() {
           that.notify(); //The controller notifies the view parser that it can continue.
         });
      };
    });
    
    authModule.controller("registrationController", function() {
      //Do more controller stuff here...
    });
 
    //Init the application.
    app.init();
  });
})();
```