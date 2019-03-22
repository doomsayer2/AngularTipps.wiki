<p align="center"><img src="https://github.com/doomsayer2/hello-world/blob/master/angular-card.png" width="280"></p>

```javascript
Angular is a framework for building client applications in HTML and JavaScript, 
or by using a language like TypeScript, which ultimately compiles to JavaScript.
```
This is the second part of the Angular Tipps series, I, doomsayer, created and collected over the past years developing it. For the first part, visit the following link: [First Part](https://github.com/doomsayer2/AngularTipps/wiki/Angular-Tipps---First-Part)

### Navigation:

Tipp Nr.: | Tipp Nr.: | Tipp Nr.:
--- | --- | ---
31: [Route Params](#tipp-31-route-params)  | 32: [Nested Routes](#tipp-32-nested-routes) | 33: [Route Guards](#tipp-33-route-guards)
34: [Route Guards Leaving](#tipp-34-route-guards-leaving) | 35: [Pass Data Direct](#tipp-35-pass-data-direct)  | 36: [Resolver](#tipp-36-resolver)
37: [Enable Hash](#tipp-37-enable-hash) | 38: [Observable Detail](#tipp-38-observable-detail)  | 39: [Observable Creation](#tipp-39-observable-creation)
40: [Observable Enhanced](#tipp-40-observable-enhanced)  | 41: [Observable Unsubscribe](#tipp-41-observable-unsubscribe)  | 42: [Subject](#tipp-42-subject)
43: [Observable Operator](#tipp-43-observable-operator)  | 44: [Forms Basic](#tipp-44-forms-basic) | 45: [Forms Template Driven](#tipp-45-forms-template-driven)
46: [ViewChild](#tipp-46-view-child)  | 47: [Form Validation](#tipp-47-form-validation) | 48: [Local Ref](#tipp-48-local-ref)
49: [Local Ref](#tipp-19-local-ref) | 50: [Form Add Controls](#tipp-50-form-add-controls) | 51: [Change Forms](#tipp-51-change-forms)
52: [Reactive Approach](#tipp-52-reactive-approach)  | 53: [Quotes](#tipp-53-quotes) | 54:[Form Validation](#tipp-54-form-validation)
55: [Form Array](#tipp-55-form-array)  | 56: [Custom Validators](#tipp-26-custom-validators) | 57: [Async Validators](#tipp-57-async-validators)
58: [Form Methods](#tipp-58-form-methods) | 59: [Pattern Validator](#tipp-59-pattern-validator) | 60: [Pipes](#tipp-60-Pipes)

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

## Tipp 36 Resolver
In order to run some code before a route is rendered, we can use a special service, which is called the `Resolver`. The difference to "**canActivate**" is that the Resolver will always render the route, but performs some "_pre-loading_", what we can define, before he does that. In order to implement a Resolver, we have to create a service, that implements the interface `Resolve`, which is a generic type, that has to wrap an item or data field we will get there in the end.
Of course we also need to implement the `resolve()` Method, which gets 2 arguments again. The function definition looks like this:
```javascript
resolve(route: ActivatedRouteSnapshot, state: RouterStateSnapshot): Observable<T> | Promise<T> | T {

    ...
}
```
In order to use a resolver service then, we have to add the property `resolve` to a route and as an argument pass an object which contains the Resolver service:
```javascript
{
    path: ':id',
    component: ServerComponent,
    resolve: {server: ServerResolver}
}
```
The return value of this Reslover, which is basically an Observable will also go into the data property of the route service. So we can subscribe to this property in order to get notified about changes.

## Tipp 37 Enable Hash
Routing with Hashes "**#**" is needed if the server can't handle the paths right. The "**#**" will tell the server to only handle all before it and the rest is handled by our application. To enable the hashes, we can add the following configuration at our routes:
```javascript
RouterModule.forRoot(appRoutes, {useHash: true})
```

## Tipp 38 Observable Detail
An **Observable** can be thought of as data source. In most of the projects an Observable is just an object, that is imported from a third party package called '_RXJS_' to enhance the functionality of our projects. The basic pattern is that we have an `Observable` and an `Observer`. Between those two entities we have a stream or timeline, which the Observable uses to emit multiple events or data packages. For example, the Observable could emit data if we do it with a service or a button. So when the button is clicked the Observable emits data again. Furthermore, it can be connected to an HTTP request. Of course there are numerous other possibilities to trigger an Observable.
On the others side of the Observable stream sits the Observer or multiple Observers. There are 3 ways of handling data packages:
* Handle normal data
* Handle the error
* Handle the completion of the observable
 
So we can write our code inside these 3 "hooks". For example, write code for when new data arrives or an error occurs or when the Observable is completed (some doesn't have to complete, e.g. a button Observable can be triggered several time).

_**We are using Observables to handle asynchronus tasks (We don't know when they will happen or how long they need to complete).**_
The major advantage of Observables are their operators. For example we can map the data or manipulate it easily with the '_RXJS_' extensions, that can be imported separately.

## Tipp 39 Observable Creation
In order to create an Observable we have to add the "**Reactive Extentsions - RXJS**" library, which is split into several sub modules in order to not load all functionality unnecessarily. So for example to create a simple Observable that emits data in a 1000ms time rate we use the following code:
```javascript
import { Observable } from 'rxsj/Observable'     --> The Observable class to use
import 'rxjs/Rx';                                --> General library with all the functionality for the operators

...

const myNumbers = Observable.interval(1000);        --> Creates an Observable the emits every 1s
```
Later we can subscribe to the Observable we created. We do this by using the `.subscirbe()` method and the 3 ways of handling data packages:
```javascript
...

myNumbers.subscribe(
    (number: number) => {
        console.log(number);
    }
);
```

## Tipp 40 Observable Enhanced
Now in order to create a more enhanced Observable and further customized one, we can use the `.create()` method of the Observable class. The function expects the asynchronus code as argument, our Observable should perform:
```javascript
const myObservable= Observable.create((observer: Observer<string>) => {
    setTimeout(() => {
        observer.next('first package');                // We send the first data, which is a string to our Observer after 2s
    }, 2000);

    setTimeout(() => {
        observer.next('second package');               // We send the second data, which is also a string after 4s
    }, 4000);

    setTimeout(() => {
        observer.error('this does not work');          // Now we send a fake fail message after 5s
    }, 5000);
});
```
We have to pass here the Observer in order to tell him when he receives which data. We basically need to build the "bridge" between the Observable and it's Observer/s. The example above sends data two times, where both of the two times the data is just a `string`. The third time it sends a fake error message in order to react to this too. We have to inform the Observer what data will be sent, and thats why we are adding the string type between the diamond operator.
After creating the Observable and telling it's Observer/s what to expect, we can now subscribe to it:
```javascript
myObservable.subscribe(
    (data: string) => { console.log(data); },
    (error: string) => { console.log(error); },
    () => { console.log('completed'); }
);
```
In order to get in the "**completed**" state, the observable has to emit the message. This can be done by calling the `.complete()` method, like we did with the two others `.error()` and `.next()`; After the completed method is called all other streams are stopped as the Observable is finished.

## Tipp 41 Observable Unsubscribe
Observables that are not completed and still have a subscription need to be unsubscribed once we are finished with our tasks. If an Observable never completes we can easily create memory leaks. In order to avoid such memory leaks, we need to make sure to unsubscribe whenever we leave the area where we handle to Observable (e.g. leave the component). This unsubscribe is done most of the time in the `OnDestroy` lifecycle hook of the component that handles the subscription. In order to unsubscribe we first need to store the Observable in a `Subscription` property at our component class:
```javascript
customObsSubscription: Subscription            --> Add the import for the Class

...

ngOnDestroy() {
    this.customObsSubscription.unsubscribe();    --> Cancel the Observable subscription and clean up
}
```

## Tipp 42 Subject
A `Subject` is basically like an Observable but with more flexibility if we want to push emit changes. In order to create a Subject, we first have to import it from the "_RXJS_" library. When we create the object we can use several convenient methods, like the `.next()` method, that is also available on Observables. The most important about a Subject is, that it's Observable and Observer at the same time. So we can use the Observer part by pushing a new value and the Observable part by subscribing to the same object. However, it's still important to unsubscribe if we leave the component in order to avoid memory leaks.

## Tipp 43 Observable Operators
Operators of Observables allow us to transform the data we receive, but still stay in the context of the Observable. The operators are mostly imported separately as there are numerous ones and not all are needed. The import of the "_RXJS_" stuff mostly happens in a seperate file, called `rxjs-operators.ts`, or anything like that. After the Operator finished it's work on the current data or Observable, it will return the new data and a new Observable of that data. That also means we are able to chain Operators together, as each one is returning an Observable again.

## Tipp 44 Forms Basic
In Angular we have to handle the forms client side. If we want to pass data to a server than, we have to use http services. However, forms are handled on the client, while we distinguish between 2 approaches at handling forms:
* **Template-Drive**: We set our form up in the template of our component and angular will automatically infer the structure of our form from the DOM.
* **Reactive**: Here we define the structure in typescript code and also set up the html code and we manually connect both. The big benefit is the greater control we have over the form.

In Angular the forms are missing the `action` and `method` attribute, as Angular is handling the form.

## Tipp 45 Forms Template Driven
Template Driven Forms are very handy and come shipped with the basic Angular core. The most important Module here is the `FormsModule`, which includes a whole bunch of functionality. By using the `<form></form>` element Angular automatically creates a JS representation of the form. In order to tell Angular what element is a "**control**" element, we have to add the directive `ngModel`. Furthermore, we need to add the `name` attribute in order to help Angular distinguish between the controls.

Now if we want to submit the form, we could use the submit button of course, but Angular offers another directive or event, that behaves like a normal `(click)=""` event. It's called `(ngSubmit)=""` and can only be applied to forms. In order to get access to the JS object of the form we create in html, we have to add a local reference with "**#**" and set it equal to `ngForm`:
```javascript
<form (ngSubmit)="onSubmit(f)" #f="ngForm">
...
</form>
```
This will return the form object to our self defined method, where we can retrieve it. It's of type `NgForm`, which has to be imported first:
```javascript
onSubmit(form: NgForm) {
    console.log(form);
}
```
The object contains a lot of useful properties that give us further information about the state of the form. All these properties are collected and updated by the angular system itself.

## Tipp 46 View Child
Another method to get the data of the form is, to use the `ViewChild`, which allows us to access a local element reference. The benefit here is that we can access the form even before it's used and have further controls over it. However, most of the time the previous approach is decent enough. 
In order to access it via the `ViewChild`, we have to store the reference again in the html and than access it with the following decorator:
```javascript
@ViewChild('f') singupForm: NgForm;
```

## Tipp 47 Form Validation
Another important part of forms are the validations. We can validate of course on the server, however on the client is much faster and responsive to the user. For example we can use the keyword `required` which is shipped by default with html. However, angular will detect that attribute and automatically handle the validation with a built in directive. Another built in directive of angular is the `email` directive, which can be added to input fields of type email for example. Angular will dynamically control the state of such elements then. We can see this reflected in the JS object we can retrieve of the form and style the inputs for example.

## Tipp 48 Local Ref
A local reference on a html element with "**#element**" for example, lets us use all properties or even methods that come with the element and are added by angular, within the html file.
Furthermore, we can also assign the `ngModel` to a local reference, which allows us then to access even further properties of the element. We can also set a default value, by using property binding on the ngModel we added to the element and a pre defined property in the components class which holds the default value. For example, the following element has all the mentioned features implemented:
```hmtl
<label for="email">Mail</label>
<input
    type="email"
    id="email"
    class="form-control"
    [ngModel]="defaultMailAddress"     <!--Variable with the default mail address-->
    name="email"
    email
    #email="ngModel">   <!--Local reference bound to model-->
<span class="help-block" *ngIf="!email.valid && email.touched">Please enter a valid email!</span>  <!--Using the local reference properties-->
```

Of course we can also use two way data binding with the `ngModel`.

## Tipp 49 Model Group
We can group the data of multiple inputs in a form by wrapping all elements inside a div for example, that has the directive `ngModelGroup` on it, which needs to be set equal to a string, which is the keyname for this current group. In order to get access to the JS object of the current html element, we have to assign a local reference which also has to be set equal to a string. For example:
```html
<div id="user-data" ngModelGroup="userData" #userData="ngModelGroup">
...
</div>
```

## Tipp 50 Form Add Controls
To make a radio button for example viewable in the JS object of the form, we have to add the ``ngModel`` directive again to the radio button. This will bring it's value into the values array of the JS object that angular creates for us out of the form.
```html
<div class="radio" *ngFor="let gender of genders">
    <label>
        <input
            type="radio"
            name="gender"
            ngModel
            [value]="gender">
            {{ gender }}
    </label>
</div>
```

## Tipp 51 Change Forms
If we have a reference or JS object of the whole form available in our `component.ts` file, we can update either the whole form by using the `setValue()` method or only parts of the form by using the `patchValue()` method, which is part of the form property. Furthermore, we can use the `reset()` method in order to reset the form to a blank state or even a populate it again with some values, by passing the exact same object as to the `setValue()` method.

## Tipp 52 Reactive Approach
In the reactive approach, the forms are created within the `.ts` code and programatically. We need the important Class `FormGroup` in order to get several methods, provided by angular that make the creation of the form much easier. Furthermore, in order to make the reactive forms work, we need to import the "ReactiveFormsModule" in our app.module.ts file. With this we are able to build our form in our .ts file and connect it back later to the actual .html code. In order to initialize the form programatically, we need to call the constructor of `FormGroup` and pass him a JSON Object, which configures the form. So for example in order to add controls to our form, we have to pass basically "key: value" pairs to the object. The controls also have their own Constructor, the `FormsControl` which excpects a number of input variables. A basic setup could look like this:
```javascript
...
signupForm: FormGroup;

ngOnInit() {
  this.signupForm = new FormGroup({
  'username': new FormControl(null),
  'email': new FormControl(null),
  'gender': new FormControl('male')
});
...
```

In our actual .html file we have the basic form setup and want to connect now our reactive form with the basic form. So we are adding the functionality and the dynamic change. Therefore we add to our `<form>` a new directive that comes with the "**ReactiveFormsModule**" and is called `formGroup`. With this directive can porperty bind our previous created form in our code. In order to tell angular which controls, we created, should be linked to the actual inputs of the form, we have another directive thats called `formControlName`. So an example could look like this (with reference to the example above):
```html
<form [formGroup]='signupForm'>
  <div class="form-group">
    <label for="username">Username</label>
      <input
         type="text"
         id="username"
         formControlName='username'
         class="form-control">
  </div>
  <div class="form-group">
    <label for="email">email</label>
       <input
           type="text"
           id="email"
           formControlName='email'
           class="form-control">
  </div>
  <div class="radio" *ngFor="let gender of genders">
    <label>
       <input
           type="radio"
           formControlName='gender'
           [value]="gender">{{ gender }}
     </label>
  </div>
  <button class="btn btn-primary" type="submit">Submit</button>
</form>
```
In order to submit the form now, we also use the `ngSubmit` directive on the form. The difference here to the template driven approach is that we don't need to get the form by using a local reference. So after we add the method for the `ngSubmit='onSubmit()'` in our .ts file, we are able to just get access to the form by using our previous created variable. This approach makes it much easier to match the form structure in our code to our actual model.

## Tipp 53 Quotes
In general a good tip and practice not only for angular, but if we want to make sure our keys in objects stay the same, if we reference them somewhere else for example in a .html file, we have to wrap them in single quotes or double quotes. This will perserve the name even during minficiation of the .js code.

## Tipp 54 Form Validation
Now in order to validate a form, we have to use the second parameter of the `FormControl` constructor, which expects a `Validator` object. This object has several implemented validators, like the "**required**" attribute for example:
```javascript
'username': new FormControl(null, Validators.required),
```
To pass more validators then one, we can use an array of validators as second argument. Furthermore, we can get access to the controls from the .html files viewpoint by just adding the name of our form and use the `.get()` method to gain the reference to the passed control. For example:
```html
<span
*ngIf='signupForm.get("username").valid && signupForm.get("username").touched'
class='help-block'>Please enter a valid username!</span>
```
However, we might have a nested form too and therefor need to pass a path to the `.get()` method in order to get child controls for example. In order to get new Groups we just have to wrap the controls we want to group in the `FormGroup` constructor. However, we have to change this also in the .html structure. We need to introduce the `formGroupDirective` and pass this the outer control name of the group. The path then to the child control elements is than seperated by dots.

## Tipp 55 Form Array
Another important class is the `FormArray`, which basically holds an array of controls. In order to initialize it we have to pass an array to the constructor (can be either with pre-defined controls or empty). This object or class can be used for example in order to let the user dynamically add properties to a list, like his "**hobbies**". To display this array than in the .html file, we have to use the `formArrayName` directive, which get's the typescript object assigned. This will allow us to access all elements in the array or typescript object of the form.

## Tipp 56 Custom Validators
When we use the reactive approach to create forms, we can build our own validators. So for example, we won't allow some specific usernames to be taken. A validator is nothing more than a function that get's automatically executed by angular, once it checks the validity of the form. So for our username blocking validator, we just add a function with the following look. The speciality here is that the function needs a control as argument and returns a key value pair. If the validation is successful we have to pass nothing or null that is important. This is how we tell angular that the form control is valid.
```javascript
forbiddenNames(control: FormControl): {[s: string]: boolean} {
const forbiddenNames = ['Mark', 'Power'];

if (forbiddenNames.indexOf(control.value) !== -1) {
    return {'nameIsForbidden': true};
}
    return null;
}
```
Angular adds the error codes to each individual control and one of it's properties, called "**errors**". This can be used for checking in the .html file for our self defined validator property. In our example case here it would be "**nameIsForbidden**".

## Tipp 57 Async Validators
We can also create asynchronus validators, which will be used once we have to check the input of the user in a database. These validators can be created basically the same way, but we will return a Promise or an Observable instead of the array of the previous example. If the validation fails we have to return a key value pair object with the information. Otherwise we have to return null or nothing again. The asynchronus validators are assigned inside the `FormControl` constructor as third argument.

## Tipp 58 Form Methods
Every form or control has 2 observables that track changes to it. Those two hooks are the `valueChanges` and `statusChanges` properties of the overall form or any form control. Of course like in the template driven approach, we can also update or patch some values by using the respective methods. Finally we can also reset the values of the form after submitting it for example by using the `.reset()` method.

## Tipp 59 Pattern Validator
The pattern validator, can be used in order to check the user input of a form against a regular expression. The validator can be added to an "<input>" element for example by using the property binding method of angular or the interpolation, as regular expressions are most likely a string. So one validator could be for example a validator on a input element that checks if the numbers are not negative:
```html
<input
    type='number'
    id='amount'
    class='form-control'
    name='amount'
    ngModel
    required
    [pattern]='"^[1-9]+[0-9]*$"'>
```

## Tipp 60 Pipes
Pipes are a feature built into angular, which allows us to transform output in our template. The main purpose of a pipe is to transform output. Consider the following example (a defined property of a username in our component):
```javascript
username = 'Max'
```
To output now this username in our template we can use the string interpolation:
```html
<p>{{ username }}</p>    // Output: Max
```
However, we would like to have the output only upper case when we output it and not in the component definition. That's the right moment where we use a **pipe**:
```html
<p>{{ username | uppercase }}</p>    // Output: MAX
```
Here we are using one of the built in pipes that ship with angular. Some others are for example:
* uppercase (Transforms the output to upper case)
* date (Transforms the output in a much nicer date format)


***
[<img align="right" src="https://github.com/doomsayer2/hello-world/blob/master/back-to-top.png" width="50px">](#)
# [Part 3 --> Click](https://github.com/doomsayer2/AngularTipps/wiki/Angular-Tipps-Third-Part)


