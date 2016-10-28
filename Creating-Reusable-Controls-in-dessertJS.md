# Reusable Components in dessertJS

*A guide to encapsulating functionality in dessertJS components*

A component in dessertJS is an isolated piece of functionality that lives outside of the typical dessertJS view controls. Unlike view controls, which are single instances of an element on a page, a component can be made up of a big segment of HTML that is wrapped in its component logic. Components get initialized during the same life cycle as other dessertJS view elements, but they have a behave very differently under the hood.

Let's look at the following HTML snippet as an example.

```html
<div dsrt-view="view">
  <!-- dsrt-control is the directive that tells the view renderer to treat that as a control. -->
  <input type="text" placeholder="Placeholder text..." dsrt-control="tbTest" />
</div>
```

The `dsrt-control` attribute on the text input above tells the dessertJS view renderer to treat that as a control and compile it into the view's control hash table. The view's control hash table is a hash table of jQuery objects based on the elements in `dsrt-view` scope that have `dsrt-control` attributes. The hash table key will be the value of the `dsrt-control` attributes. Therefore, to access the control in the controller we'd access it like so `$scope.view.controls.tbTest`. Since tbTest is a jQuery object, the jQuery API is available to use to set up any event listeners, or interact with that control at this point.

Components, on the other hand, do not get added to the view scope as jQuery objects. Components have their own constructors that allow the component to expose an API to the user. The component is defined, and registered when the application is being configured. This allows dessertJS to know how to construct instances of the component when they are encountered in the view HTML.

See the JavaScript example on how to register a component.

```javascript
(function() {
  "use strict"

  //For brevity, we'll skip the require imports
  var app = dessert.app("sample", function() {
    this.src = "./views/"; //Where the views live
    this.templates = "./templates/"; //Where the templates live.
  });

  app.components.register([{
    name: "sampleComponent",
    //entry is a JavaScript path for require. Don't add .js extension.
    entry: "./components/sample"
  }]);
    
  app.init();
})();
```

We've registered the component with the application now, but we still haven't looked at how to set up a component using our `dessert.component` module. Let's take a look below at what our sample component might look like in the most simple terms.

```javascript
(function() {
  "use strict";
  
  define([
    "dessert.component",
    "jquery"
  ], function sampleComponentModule(
    component,
    $
  ) {
    
    var sampleComponent = component.extend(function() {
      //this.render does the rendering for dessertJS, and notifies
      //the dessertJS view renderer when it's done.
      this.render = function(done) {
         var html = '<input type="text" placehlder="Enter some text..." class="sampleTb" />'
                    .concat('<input type="button" value="Alert!" class="alertBtn" />');
         var elem $(html);

         //Done is a callback passed to use from the view renderer. It's a way for us to tell
         //the view renderer that our rendering is complete, and it can continue to initialize our
         //component.
         done(elem);
      };
 
      //This is the actual constructor for our component.
      this.constructor = function(elem) { //elem is our view element that we rendered above.
        //Now that we have the elem that we constructed earlier, we can expose some
        //functionality to the users of our component.

        var sampleTb = elem.find(".sampleTb");
        var alertBtn = elem.find(".alertBtn");

        alertBtn.click(function() {
          alert(sampleTb.val().trim());
        });

        this.setValue = function(value) {
          sampleTb.val(value);

          return ths;
        };

        this.getValue = function() {
          return sampleTb.val();
        };
 
        this.clearValue = function() {
          sampleTb.val("");

          return this;
        };
        
      };
    });

    return sampleComponent;

  });
})();
```

To tie it all together, and see how we can use the newly created component in our view, see the example HTML snippet below.

```html
<div dsrt-view="view">
  <div dsrt-component="sampleComponent" id="sample"></div>
</div>
```

Because components get loaded into a `components` hash table in the view, you must give your component instance an Id that will be used to identify it in the view `components` hash table. Let's see an example controller below that shows how to interact with our sample instance of the sampleComponent component.

```javascript
//Assuming we're still working in the app context above.

app
.module("sample")
.controller("sampleController", function() {
  var _view;

  this.scope = function($scope) {
    _view = $scope.view;
  };

  this.init = function() {
    _view.components.sample.resolve(function() {
      //Components are loaded asynchronously - the .resolve() call allows us to set
      //a listener for when the component notifies us that it is fully loaded.
      //Once our calllback gets executed, the component is fully loaded.
 
      //Now we have access to the component API!
      this.setValue("I am fully loaded!!!");
    });
  };
});
```

Components are highly-reusable pieces of functionality that are very handy when we want to reuse a segment of functionality consistently with a common API. They are also handy because constructing instances is very easy to do, and only requires one line of HTML to do so. All of the functionality you get for one line of HTML is extremely handy, considering that we have fully encapsulated our functionality into a reusable class.