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

