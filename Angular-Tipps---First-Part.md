<p align="center"><img src="https://github.com/doomsayer2/hello-world/blob/master/angular-5-training-in-chennai.png" width="180"></p>

```javascript
Angular is a framework for building client applications in HTML and JavaScript, 
or by using a language like TypeScript, which ultimately compiles to JavaScript.
```
There are numerous other great websites and tutorials available that help you diving into Angular further more. Angular is a fantastic framework that lets us create powerful desktop or mobile applications. Even cross hybrid development is possible. This wiki won't give an introduction to Angular or Angular 6 or the features and enhancements. However, I will give some basic tipps, I collected over the past years and months. Most of them are applyable to Angular 6 and all other versions. If there is a specific version feature it will be marked.


### Navigation:

Tipp Nr.: | Tipp Nr.: | Tipp Nr.:
--- | --- | ---
1: [Basic Boilerplate](#tipp-1-basic-boilerplate)  | 2: [Components Structure](#tipp-2-components-structure) | 3: [Observables Desc.](#tipp-3-observables-desc)
4: [Angular CLI Start](#tipp-4-angular-cli-start) | 5: [Angular CLI Creation](#tipp-5-angular-cli-creation)  | 6: [Binding](#tipp-6-binding)
7: [Event Emitter](#tipp-7-event-emitter) | 8: [Two Way](#tipp-8-two-way)  | 9: [Dynamic Class](#tipp-9-dynamic-class)
10: [Dynamic Styles](#tipp-10-dynamic-styles)  | 11: [Project Content](#tipp-11-project-content)  | 12: [Style Rules](#tipp-12-style-rules)
13: [Observable Again](#tipp-13-observable-again)  | 14: [Serving Idea](#tipp-14-serving-idea) | 15: [Component Selectors](#tipp-15-component-selectors)
16: [Load External](#tipp-16-load-external)  | 17: [Angular Augury](#tipp-17-angular-augury) | 18: [Encapsulation](#tipp-18-encapsulation)
19: [Local Ref](#tipp-19-local-ref) | 20: [View Child](#tipp-20-view-child) | 21: [Lifecycle Hooks](#tipp-21-lifecycle-hooks)
22: [Content Child](#tipp-22-content-child)  | 23: [Custom Directive](#tipp-23-custom-directive) | 24:[Renderer Module](#tipp-24-renderer-module)
25: [Host Binding](#tipp-25-host-binding)  | 26: [Switch](#tipp-26-switch) | 27: [Di Levels](#tipp-27-di-levels)
28: [Service Events](#tipp-28-service-events) | 29: [Router Link](#tipp-29-router-link) | 30: [Route Variables](#tipp-30-route-variables)

***

## Tipp 1 Basic Boilerplate
A basic boilerplate or setup for an angular project should contain the following structure. It helps you creating a new angular application and understand what angular basically is. It's taken from a file called "app.module.ts" which is mostly the starting point of the application.
```javascript
/* Every angular application needs a root module. This file represents the route module
* of the application where the whole program starts.
* -) NgModule -- is used to define the module and is part of the angular core library.
* -) BrowserModule -- is required by any applciation that will run in the browser. Contains
* necessary directives such as ngFor or ngIf.*/

import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { AppComponent } from './app.component';

@NgModule({
  imports: [BrowserModule],            //Here the module declares all parts it needs.
  declarations: [AppComponent],     //Here components, directives and pipes that belong to this module are declared
                                             //Note: Each component, directive and pipe should only belong to one module.
  bootstrap: [AppComponent]       //Here it's defined which is the starting point of the app
})

export class AppModule { }
```
_**Bootstrapping:**_ In computer science, the term (usually shortened to booting) usually refers to the process of loading the basic software into the memory of a computer after power-on or general reset, especially the operating system which will then take care of loading other software as needed. For angular this means basically "Start the application".

## Tipp 2 Components Structure
Components are nearly the most important part of every angular application. They will be explained in the following very briefly in order to give a good introduction and also highlight their features:
* Imports
* Metadata
* Component class
Every angular component needs to import "Component" from the angular core. The Component decorator `@Component` is used in order to define the components metadata. An example declartion can be seen here:
```javascript
@Component({
  moduleId: module.id, //Important to identify and use a relative path to the component.
  selector: 'd3-app', //The name of the html tag, css class, or attribute that is later used to render the component.
  templateUrl: 'componentsHTML/app.component.html',
  styleUrls: [], //Reference here any stylesheets that should be applied.
  providers: [] //Add here all services that are used by the component or needed.
})
```
The meta data tells angular how to process the component, while the logic is located in the class of the component. Best practice is to use the `templateUrl` property to declare the relative path to an external html file with the components html. There are also other options like `stlyeUrls` or the providers (also child components of current can access) array which adds the services that are used by the component. The service still has to be imported by the component though.

The class of the component contains the logic. It contains variables, a constructor, functions, etc. An example declartion of a class can be seen in the following code snippet:
```javascript
export class AppComponent {
  @Input() name: String;

  constructor() { } //Constructor function

  ngOnInit() { } //Angular events. There are more custom event callbacks.

  changeName() { //Custom functions
    this.name = 'Bob';
  }
}
```
```diff 
+ IMPORTANT: The "this" refers to the component and is equally or nearly equal to the $scope of angular 1.
```

## Tipp 3 Observables Desc
Observables are powerful and helpful in Angular. Here is a quote that describes them acutally really well:
> You can think of an observable as an array whose items arrive asynchronously over time. Observables help you manage asynchronous data, such as data coming from a backend service. Observables are used within Angular itself, including Angular’s event system and its http client service. To use observables, Angular uses a third-party library called Reactive Extensions (RxJS). Observables are a proposed feature for ES 2016, the next version of JavaScript.

The main purpose of using Observables is to observe the behaviour of a variable. In an imperative way, a variable is only changed when its state is mutated by assigning a new or updated value. The reactive approach allows variables to develop a history of evolving change, asynchronously being updated to the values of other points of data. Observables follow the Observer pattern, where a single piece of state (the Observable) is watched by one or more Observers which can react as it changes over time.
At a low level, the Observable acts as an event emitter, sending a stream of events to any subjects that have subscribed to it. The Observable object doesn't contain any references to the subject classes itself: instead, an event bus is used to decouple publishing and subscribing concerns. What we get is an asynchronous stream of values that can be operated on using common iteration patterns.

## Tipp 4 Angular Cli Start
The Angular CLI makes it easy to create angular applications with a default set of already built in functionality and a professional project setup. It has an build system included already, which is webpack, infrastructure for unit tests and much more.
To install it gloabally and make it avaiable on the whole system use the following command:
```
npm install -g @angular/cli
```
In order to create a new angular app, just type the following command:
```
ng new <nameOfApp>
```
After the files are created, a default setup is made, which has various files and already karma and jasmin tests included. In order to start the application or the example just type: `ng serve
A brief introduction to the folder structure is given in the following, while a more precise look needs research. The structure consists of the following main parts:

* e2e - Folder
  * Contains configuration for end to end testing
* node_modules - Folder
  * Contains necessary libraries and project dependencies
* src - Folder
  * Contains all of the angular code
* Several configuration files
  * package.json: As usual includes all dependencies and various script commands
  * Readme.md: Important information and further links for details

To finally build the application, the following command can be used: `ng build`

## Tipp 5 Angular Cli Creation
The Angular CLI can also be used to create classes or components. For example in order to create a new class along all necessary files, type the following command:
```
ng generate class <ClassName>
```
Same goes for any service that should be used in the application. Type the following command to create a service:
```
ng g service <ServcieName>
```
## Tipp 6 Binding
In Angular there is a difference at variable binding, especially by using the {{ }} notation for binding. The {{ }} converts the javascript statement inside to a string (interpolation). In order to pass a javascript object the property needs to be wrapped inside of [ ] and the interpolation with double curly braces can be omitted. The following examples show it.

First of all normal **INTERPOLATION**:
```html
<my-card title='{{ card.title }}'></my-card>  <!--This will pass the title property as string to the custom component.-->
```
In Contrast, **PROPERTY BINDING**:
```html
<my-card [title]='card.title'></my-card>   <!--This will pass the title property as javascript object to the custom component.-->
```
Furthermore it's possible to give a component a event or handle events with components by using the ( ) notation, **EVENT BINDING**, for the attribute or event. For example:
```html
<my-card (finishCardLoad)='onFinishCardLoad()'></my-card> <!--This would pass the event finishCardLoad to the custom component.-->
```
This will subscribe to the event "finishCardLoad", which has to be implemented inside the component or emitted. This is a custom event. Of course we could bind to already implemented events, like (click) or (drag).

A specific edge case it the two way data binding, which is called "Banana in a box" and can be done, by using the following directive, ngModel. 
Example **TWO WAY BINDING**:
```html
<input [(ngModel)]='username'>        <!--Here we bind to the property username of the respective component-->

<p>Hello {{username}}</p>
```

## Tipp 7 Event Emitter
With the event emitters it's possible to subscribe to event emitters them self or specific events as they are working as Observables. So for example if an event emitter is created, more subscribers can take part in the event emitter:

```javascript
let e = new EventEmitter();
e.subscribe(function() {
     console.log('First subscriber.');
});
e.subscribe(function() {
     console.log('Second subscriber.');
});

e.emit() --> This tirggers an event and all subscribers that listen.
```
Over the emit function it's also possible to push or send parameters, that can be catched iniside the subscribers.

## Tipp 8 Two Way
In order to make a double bound variable and save a lot of code angular provides a module "FormsModule" which offers the functionality of `[(ngModel)]` that helps us create a fast two way data binding. So if the variable is changing in the view also the variable in the model is changed. This is an awesome feature of Angular which removes unnecessary code and greatly enhances the application.
Of course we are not restricted to only use the ngModel, we can also create our own two way data binding properties, by following the following requirements:
* Introduce a property binding (e.g. [foo])
* Introduce a event binding with the same name, plus a Change suffix (e.g. (fooChange))
* Make sure the event binding takes care of property extraction (if needed)

For example a custom counting component:
```javascript
@Component()
export class CustomCounterComponent {
  ...
  counterValue = 0;
  @Output() counterChange = new EventEmitter();

  @Input()
  get counter() {
    return this.counterValue;
  }

  set counter(val) {
    this.counterValue = val;
    this.counterChange.emit(this.counterValue)
  }
  ...
}
```
Now we can use it like this:
```html
<custom-counter [(counter)]="someValue"></custom-counter>

<p>counterValue = {{someValue}}</p>
```

## Tipp 9 Dynamic Class
In order to dynamically render a class for an angular component or assign a class based on a condition it's possible to use the bracket notation []. The following example shows the assignment of a bootstrap class based on a condition.
```html
<li class='list-group-item'
     [class.list-group-item-success]='listItem.myNumber >= 5'>       <!--This will make any listitem green which meets the condition.-->
</li>
```
Another but more elegant way is to use the directive "ngClass" which either accepts an array of classes, that are assigned to the list element or any element or an object which allows the definition of property and values with conditions. The following example shows it:
```html
<li *ngFor='let todo of todos' class='list-group-item'
     [ngClass]='{"list-group-item": true,               <!--Default this class.-->
     "list-group-item-success": todo.urgency == "low",  <!--If condition is met assign this.-->
     "list-group-item-danger": todo.urgency == "high"}' <!--If other condition is met assign this.-->
>
```
It's even possible to outsource the object generation into a function which further enhances the readability.

## Tipp 10 Dynamic Styles
The same procedure for classes in angular is also possible for styles to apply them dynamically and with conditions. Either use bracket notation [] or also "ngStyle" which offers the same possiblities like ngClass.

## Tipp 11 Project Content
When using custom components it's often necessary to add also html inside of them. So for example the component `<my-card>` could include further html inside. In order to display this, the component needs to have inside it's definition the `<ng-content></ng-content>` tag. Wherever this tag is placed the content will be displayed that is passed to the component.
If more content should be passed to the component it's possible to use the "select" attribute for the ng-content tag. It will serve as a catch-all and will receive all children that did not match any of the other ng-content elements. Then it's easy to differ where each content part should be displayed.

## Tipp 12 Style Rules
An important feature of angular is the use of the "styles" key in the component declaration (or "stylesUrl"). This allows the definition of a specific style for the current component. All style rules are only applied to html elements of the current component.

## Tipp 13 Observable Again
The concept of Observables is powerful and now comes to the world of JavaScript. With current ES6 the feature isn't implemented in Browsers yet, thats why it has to be added over third party libraries. Basically Javascript and Typescript are asynchronous programming languages. By using observables it's possible to get notified when new data is arriving. Observables are streams and have a workflow defined. For example the print of the data is a workflow and if the data Array changes, the print will happen again as it's watching for it.

## Tipp 14 Serving Idea
A common way to serve Angular apps is by using an express server which communicates with a database and gets the data. The server also serves the angular application that is rendered on the client site.

## Tipp 15 Component Selectors
Component selectors can not only be elements, but also attributes or classes. Examples are shown below:
```javascript
@Component({
 selector: 'my-component'          // Element style
 selector: '.my-component'         // Class style
 selector: '[my-component]'        // Attribute style
})
```

## Tipp 16 Load External
The `angular-cli.json` can be used in order to load further scripts or stylesheets that should be available global in the application. To do this, we need to include the paths to the respective files, in the `angulari-cli.json`. For scripts we use the `scripts[]` array and for styles we use the `styles[]` array.
```json
"styles": [
    "styles.css",
    "../node_modules/bootstrap/dist/css/bootstrap.min.css"
  ],
  "scripts": [
    "../node_modules/jquery/dist/jquery.min.js",
    "../node_modules/bootstrap/dist/js/bootstrap.min.js"
  ],
```

## Tipp 17 Angular Augury
<img src="https://github.com/doomsayer2/hello-world/blob/master/AngularAugury.png" width="80">

The browser extension for Chrome [Angular Augury](https://augury.angular.io/) is useful for debugging, as it enhances the developer console of the Chrome browser. We can view Components, Services and even Injection graphs in detail. Furthermore, we can debug the state of our application as well as the state of various properties. 

## Tipp 18 Encapsulation
Components can have another attribute, which is called encapsulation. View encapsulation defines whether the template and styles defined within the component can affect the whole application or vice versa. There are Three modes available for the encapsulation:
 * **Emulated** --> Default mode, which basically encapsulates every component into it's own view
 * **None** --> Which removes the encapsulation from the component (so all elements don't get the strange ng-... attributes added)
 * **Native** --> Uses the shadow DOM technology, which is basically the same as emulated, but uses browser technology. That is not always supported especially in older browsers.
```javascript
@Component({
    // ...
encapsulation: ViewEncapsulation.None,
styles: [
    // ...
]
})
export class HelloComponent {
    // ...
}
```

## Tipp 19 Local Ref
A local reference can be placed on any HTML element. To add a local reference on an element, we have to choose any name with a "#" as prefix. So for example:
```html
<div #specialDiv></div>
```
The reference will hold then a reference to the whole HTML element and all it's properties, which makes it passable to other functions or usable in other functions. To pass the reference to a function in the .html for example, we just have to use the name of the reference, without the "#".

## Tipp 20 View Child
As the local references of .html files are not available in .ts files, we have to pass them somehow to our .ts. However, there is a way to access a local reference of an component .html within the components .ts file by using a new Decorator, which is called `@ViewChild()`. This will return an `ElementRef` to the chosen element in the parenthesis of the `@ViewChild()`, where we can pass either a Component class, to select a component or a local reference as string of an .html page.
```javascript
@Component({
  template: '<div #myProfile></div>'
})

export class MasterPage {
  @ViewChild('myProfile') userProfile: ElementRef
}
```

## Tipp 21 Lifecycle Hooks
Each angular application or component has a Lifecycle and therefore some hooks and methods, where we can step into. The following methods and Lifecycle hooks are available for each component. However, they are triggered not always.

LifeCycle Method | Occurence | Behavior
--- | --- | ---
ngOnChanges | Called after a bound input property changes. | Executed multiple times, whenever one of our bound input properties changes.
ngOnInit | Called once the component is initialized. | Gets executed only once the component is initialized. It will run after the `constructor()` method.
ngDoCheck | Called during every change detection run. | This method will run, whenever a change detection runs. We can use it to do something on every change detection cycle.
ngAfterContentInit | Called after content (ng-content) has been projected into view. | Happens only if the content is rendered inside the ng-content directive.
ngAfterContentChecked | Called every time the projected content has been checked. | This is called every time the change detection detects that the projected content in the ng-content has been changed.
ngAfterViewInit | Called after the components view (and child views) has been initialized. | Is only called once our view is rendered.
ngAfterViewChecked | Called every time the view (and child views) have been checked. | Called always when the change detection happens on our view.
ngOnDestroy | Called once the component is about to be destroyed. | Happens only if the component is about to be getting destroyed.

## Tipp 22 Content Child
Another possible decorator is the `@ContentChild()` decorator that can be used to access a local reference in a .html file, which refers to the ng-content tags. This allows us to access html elements that are passed to a component and placed inside the ng-content tags.

## Tipp 23 Custom Directive
When creating a custom Directive, we have to inject the element we are using the directive on. In the `constructor()` we have to pass a variable with the type of `ElementRef`. The instance can be used inside our directive class then. A directive has no template and hence only 2 lifecycle hooks. The **ngOnInit** and **ngOnDestroy**. By using the instance of our `ElementRef`, we are able to change the elements properties we are using our directive on. A simple example is this one, which is an attribute one:
```javascript
import { Directive, ElementRef } from '@angular/core'; 

@Directive({ 
    selector: '[appHighlight]' 
}) 
export class HighlightDirective { 
    constructor(el: ElementRef) { 
        el.nativeElement.style.backgroundColor = 'yellow'; 
    }
}
<p appHighlight>Highlight me!</p>
```

## Tipp 24 Renderer Module
It's much better to use the Renderer than the `ElementRef` as there will not always be a DOM rendered for our directive. There are special use cases of course for this kind of situation, however, it's good practice to use this method over the other. We have to import the Module `Renderer2` in order to make use of the advanced technology. This will allow us to use a couple of methods to manipulate the DOM.
To react to events that happen on the element, the directive is sitting on, we need to implement another Decorator, which is called the `HostListener`. This allows us to listen to events that happen on the element where our directive lies on. When that event gets fired on the host element it calls the associated function.

## Tipp 25 Host Binding
Another easy way instead of using the `Renderer2`, is using the `HostBinding` decorator. We bind to a property of the hosting element. To bind to properties of a native element, we just have to place them on the same element as our custom created directive. It's even possible to assign an alias for one property and use the directive then as we would normally use a custom defined property. Using the `@HostBinding()` decorator a directive can link an internal property to an input property on the host element. So if the internal property changed the input property on the host element would also change.

## Tipp 26 Switch
The following structural directive, called ngSwitch, can be used to render elements conditionally like with an if statement. However, here more cases can be defined for the directive, like a usual switch case. An example can be seen below. The directive needs to be bind, via property binding to the variable of the switch statement.
```javascript
value = 10;         // Variable defined somewhere in .ts file
```
```html
<div [ngSwitch]="value">
    <p *ngSwitchCase="5">Value is 5</p>
    <p *ngSwitchCase="10">Value is 10</p>
    <p *ngSwitchDefault>Value is Default</p>
</div>
```

## Tipp 27 Di Levels
At the dependency injection (DI) of services, there are many ways on how to inject a service. However, the most important levels of detail are the following ones. Each injection of a service creates a Singleton (unique instance of that object) throughout the various levels of detail.
Level of Detail | Behavior
--- | ---
AppModule | Same instance of the Service is available in the whole Application. Even in other services and components and all child components.
AppComponent | The same instance of Service is available for all Components, but not for other Services. However, the child components have access too.
Any other Component | Here the same instance of Service is available for the Component and all its child components.

## Tipp 28 Service Events
Services can greatly enhance the application process by using them for event changes and event emitting. For example we could create an event emitter in a service, that triggers whenever a new value gets added to an array thats stored in the service. In other components we can than subscribe to the event of the service and get therefore notified whenever a value change happens in the array. This is important as we normally return not the real reference of the array from the service, but only a copy, so it won't get accidentally changed. So for example, suppose we have a service, called **ShoppingListService** that looks roughly like this:
```javascript
export class ShoppingListService {

    private shoppingList: String[] = [
        new Item('Apple', 5),
        new Item('Beef', 1)
    ];

    getList() {
        return this.shoppingList.slice();        // Returns a copy of array
    }

    addItem(item: Item) {
        this.shoppingList.push(item);
    }
}
```
So this basic service class could be enhanced further, by adding an **EventEmitter** in order to notify components, that get the shoppingList array about a change. Therefore, the following additions should be made to the service:
```javascript
import { EventEmitter } from '@angular/core'; 

export class ShoppingListService {
    shoppingListChanged = new EventEmitter<Item[]>();        // Event Emitter which emits Item arrays

    private shoppingList: String[] = [
        new Item('Apple', 5),
        new Item('Beef', 1)
    ];

    getList() {
        return this.shoppingList.slice();        // Returns a copy of array
    }

    addItem(item: Item) {
        this.shoppingList.push(item);
        this.shoppingListChanged.emit(this.shoppingList.slice());    // Emit a copy of the newest array
    }
}
```
With this addition, we can now subscribe to the same event in any component that injects the servcie, like this:
```javascript
...

private list: Item[];

this.slService.shoppingListChanged.subscribe(
    (shoppingList: Item[]) => {
        this.list = shoppingList;
    }
);

...
```

## Tipp 29 Router Link
For routing the `routerLink` directive is important, as it holds the path to the route we want to visit upon clicking a link for example. The directive awaits normally a sting as argument, but we can also pass an array of strings to it, which then allows us to configure the routes even further. Navigation can be done with:

* absolute paths: '/servers'                 --> Appends it to the root path
* relative paths: './servers' or 'servers'   --> Appends it to the currently loaded path

To style the router links and paths, we have several directives. For example, the directive `routerLinkActive` adds a class or style to the element it sits on if the given route is active. Furthermore, it can be configured by using `routerLinkActiveOptions`.

In order to change a route programatically, we have to inject the router service in our component. Then we can use methods like `.navigate()`, which expects an array of routes or configurations, to change routes within a function for example. The navigate method doesn't know on which route we are currently operating on. In order to tell the method on which route we are currently operating on, we have to pass a second argument, where we can configure the navigation action. For example, we can pass the path it should be relative to. We need for this the currently active route, which we can get by injecting the `ActivatedRoute` service into our component.

Further Reading: [Angular Router](https://angular.io/guide/router)

## Tipp 30 Route Variables
To make routes dynamic or pass variables with them, we have to add the variables with a double colon infront of the variable name. Later in the component, that is attached to the route, we can get access to this variables. The parameters passed can be fetched in the component by using the ActivatedRoute service again. The service has a property called `snapshot`, where this property has another property called `params`, which holds all variables passed in our route. On the other hand the basic route service has also a property called `params`, which is an `Observable`. The last approach is the better one, as it informs us about changes.


***
[<img align="right" src="https://github.com/doomsayer2/hello-world/blob/master/back-to-top.png" width="50px">](#)
# [Part 2 --> Click](#)
