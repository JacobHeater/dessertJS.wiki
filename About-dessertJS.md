# dessertJS

***

## Introduction

dessertJS is a super-charged, easy-to-use, fully-featured, extensible MVC framework for the web. With dessertJS you can rapid prototype an application in just minutes due to the easy nature of getting started with the framework. The framework utilizes jQuery as a parser for interpreting your application setup. dessertJS works by decorating your HTML with recognized attributes that the framework will use to initialize the application. This does not require an extensive knowledge of CSS selectors, or a significant understanding of jQuery. 

The jQuery version that you use to set up your application is entirely configurable through dessertJS application providers. Each application can be configured with providers for view templating, and jQuery. For example, in one application you can choose to use handlebars to parse your view templates, and in another application, you can choose to use mustache to parse your view templates. dessertJS exposes a common interface for configuring your providers so that dessert knows how to interact with your view template provider.

dessertJS also relies on RequireJS's AMD implementation to break out the source code into modules. A good foundation on RequireJS would be a good starting point before attempting to jump into using this framework. There are lots of advantages to AMD, and it would be wise to get to know it, if you don't already, and dessertJS may be a good entry point into that.

## Asynchronous to the Core

dessertJS was designed to be as asynchronous as possible. Due to the nature of how dessertJS loads views dynamically into the application, partial views, and common view structures can be easily abstracted to create highly reusable view templates, and structures. This is advantageous because it encourages code reuse and allows you to load views asynchronously, instead of presenting the view content up-front when the page is requested. 

dessertJS controllers can even be configured to load asynchronously. You can defer the controller initialization until you are ready for the view parsing to being. A good example might be when a controller's `.init()` method is called, you have to make a REST call to some endpoint before the view is parsed and rendered. In this case, you can configure the controller to load asynchronously, and `notify` the framework when you're ready for the view to be rendered.

