<p align="center"><img src="https://github.com/doomsayer2/hello-world/blob/master/angular-5-training-in-chennai.png" width="180"></p>

```javascript
Angular is a framework for building client applications in HTML and JavaScript, 
or by using a language like TypeScript, which ultimately compiles to JavaScript.
```
This is the second part of the Angular Tipps series, I, doomsayer, created and collected over the past years developing it. For the first part, visit the following link: [First Part](https://github.com/doomsayer2/AngularTipps/wiki/Angular-Tipps---First-Part)

### Navigation:

Tipp Nr.: | Tipp Nr.: | Tipp Nr.:
--- | --- | ---
31: [Route Params](#tipp-31-route-params)  | 32: [Nested Routes](#tipp-32-nested-routes) | 33: [Route Guards](#tipp-33-route-guards)
34: [Route Guards Leaving](#tipp-34-route-guards-leaving) | 35: [Pass Data Direct](#tipp-35-pass-data-direct)  | 36: [Binding](#tipp-6-binding)
37: [Event Emitter](#tipp-7-event-emitter) | 38: [Two Way](#tipp-8-two-way)  | 39: [Dynamic Class](#tipp-9-dynamic-class)
40: [Dynamic Styles](#tipp-10-dynamic-styles)  | 41: [Project Content](#tipp-11-project-content)  | 42: [Style Rules](#tipp-12-style-rules)
43: [Observable Again](#tipp-13-observable-again)  | 44: [Serving Idea](#tipp-14-serving-idea) | 45: [Component Selectors](#tipp-15-component-selectors)
46: [Load External](#tipp-16-load-external)  | 47: [Angular Augury](#tipp-17-angular-augury) | 48: [Encapsulation](#tipp-18-encapsulation)
49: [Local Ref](#tipp-19-local-ref) | 50: [View Child](#tipp-20-view-child) | 51: [Lifecycle Hooks](#tipp-21-lifecycle-hooks)
52: [Content Child](#tipp-22-content-child)  | 53: [Custom Directive](#tipp-23-custom-directive) | 54:[Renderer Module](#tipp-24-renderer-module)
55: [Host Binding](#tipp-25-host-binding)  | 56: [Switch](#tipp-26-switch) | 57: [Di Levels](#tipp-27-di-levels)
58: [Service Events](#tipp-28-service-events) | 59: [Router Link](#tipp-29-router-link) | 60: [Route Variables](#tipp-30-route-variables)

***

## Tipp 31 Route Params
In order to get query parameters from the URL like "?" and "&"or jump parameters (fragment) like "#" we can make use of several directives that are part of the Router module:

* `queryParameters` 
  * expects an object with key/value pairs of the parameters we want to edit.
* `fragment`
  * expects an array or string of the fragment we want to pass e.g. "#loading"
  * only one fragment can be added to the route

In order to add the query params or the fragment programatically we can use the `.navigate()` method of the router service. The method expects as first argument the routes (as an array) it should change too and as a second argument an object with key/value pairs, that represents the query params and the fragment. For example:
```javascript
this.router.navigate(['/servers', id, 'edit'],
{
  queryParams: {allowEdit: '1'},
  fragment: 'loading'
});
```
To retrieve the parameters than in a component we need to add the activated route service again and make use of the '**snapshot**' and it's sibling properties '**queryParams**' and '**fragment**' or the better way, by using the '**queryParams**' or '**fragment**' Observable property of the route service itself and not of it's sibling '**snapshot**'. So there are basically 2 ways to access them, one is by using the snapshot that only represents the current state or by using the same properties, but as an Observable.

## Tipp 32 Nested Routes
With nested routes is possible to create child routes or sub routes of repeating routes. Let's assume we have the following route setup in our program currently:
```javascript
const appRoutes: Routes = [
    {
        path: 'servers',
        component: ServersComponent
    },
    {
        path: 'servers/:id',
        component: ServerComponent
    },
    {
        path: 'servers/:id/edit',
        component: EditServerComponent
    }
];
```
We can clearly see that the name "servers" is repeating and as we are trying to work by the principle DRY (Don't Repeat Yourself) we can implement child routes in order to reduce the duplicate names and further enhance the application. So first of all we are adding a children parameter to our root route which is called "servers".
```javascript
const appRoutes: Routes = [
    {
        path: 'servers',
        component: ServersComponent,
        children: [
        {
            path: ':id',
            component: ServerComponent
        },
        {
            path: ':id/edit',
            component: EditServerComponent
        }
        ]
    }
];
```
For the child components we need a seperate outlet as we can't load them into the same as the parent route. So we need a nested router-outlet inside our nested routes. So within the html file of the parent component that is loaded we also need to add a router-outlet tag in order to place the child components within the parent component. So for example our server component is loaded in the app component and when we change to a child path of the server, like "servers/1", we have to load it inside the server component file.
In order to handle the eventual query parameters that are passed with the parent route, we have to use a special property, once we use the `navigate()` method of the router. We can see how to use the parameter in the following sample:
```javascript
this.router.navigate(['edit'], {relativeTo: this.route,
    queryParamsHandling: 'preserve'});
```

## Tipp 33 Route Guards
**Route Guards** is a functionality that executes code, before we visit a route or before we leave a route. A simple use case could be for example, that we only want to give access to a specific component if a user is logged in. So **Route Guards** enable us to secure routes. The feature is built into the router already and is called `CanActivate`, which is an interface that forces us to implement it's method called `canActivate()`.
This method is fairly powerful and can run either synchronus or asynchronus. It expects also 2 parameters which are the `ActivatedRouteSnapshot` and the `RouterStateSnapshot`. An example definition of the function body can be seen here:
```javascript
canActivate(route: ActivatedRouteSnapshot,
state: RouterStateSnapshot): Observable<boolean> | Promise<boolean> | boolean {

    ...
}
```
To guard a route now in the routing module, we have to add the property "**canActivate**", which takes an array of all the guards we want to apply to our route and all it's child routes. So for example, we can pass the array a Service class name which implements the `CanActivate` interface.

In order to only protect the child routes of a route we can add the attribute "**canActivateChild**" to the parent route. Furthermore, we also need to implement the respective interface which is called `CanActivateChild`. We also have to implement the method `canActivateChild()` there. An example definition of the function body can also be seen here:
```javascript
canActivateChild(route: ActivatedRouteSnapshot,
state: RouterStateSnapshot): Observable<boolean> | Promise<boolean> | boolean {

    ...
}
```

## Tipp 34 Route Guards Leaving
As it is possible to control the access to a route, it is also possible to control the leaving of a route. We can do this with the "**canDeactivate**" attribute. We can use this in order to keep the user from accidental navigating away. Generally speaking all "_Guards_" have to be services. Once we add the interface with the same name to our service, we have to implement the function as well. The function body looks like this:
```javascript
canDeactivate(component: CanComponentDeactivate,
currentRoute: ActivatedRouteSnapshot,
currentState: RouterStateSnapshot,
nextState?: RouterStateSnapshot): boolean | Observable<boolean> | Promise<boolean> {

    ...
}
```
Parameters:
* component --> Component we are currently on.
* currentRoute --> Is the current route we are on.
* currentState --> The router state snapshot.
* nextState? --> Optional: Where we want to go.

In order to make it work than, we have to add the attribute to a route and reference the guard service there.

## Tipp 35 Pass Data Direct
We are also able to pass data directly with a route by using the data property at the route definition. The data property expects an object as argument. So an example route definition could be the following one:
```javascript
{
    path: 'not-found',
    component: ErrorPageComponent,
    data: {message: 'Page not found!'}
}
```
In order to retrieve the data property of a route in a component, we need again the `ActivatedRoute` service as injection in order to get access. They ways are basically the same as always. We can either use the Snapshot of the route in order to retrieve the information by accessing the data property with a key that is defined in it or by using Observables.
```javascript
this.errorMessage = this.route.snapshot.data['message'];

// OR

this.route.data.subscribe(
    (data: Data) => {
        this.errorMessage = data['message'];
    }
);
```

***
[<img align="right" src="https://github.com/doomsayer2/hello-world/blob/master/back-to-top.png" width="50px">](#)
# [Part 3 --> Click](#)
