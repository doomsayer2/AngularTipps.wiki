<p align="center"><img src="https://github.com/doomsayer2/hello-world/blob/master/angular-card.png" width="280"></p>

```javascript
Angular is a framework for building client applications in HTML and JavaScript, 
or by using a language like TypeScript, which ultimately compiles to JavaScript.
```
This is the third part of the Angular Tipps series, I, doomsayer, created and collected over the past years developing it. For the first part, visit the following link: [First Part](https://github.com/doomsayer2/AngularTipps/wiki/Angular-Tipps---First-Part)

### Navigation:

Tipp Nr.: | Tipp Nr.: | Tipp Nr.:
--- | --- | ---
61: [Parameterized Pipes](#tipp-61-parameterized-pipes)  | 62: [Custom Pipes](#tipp-32-custom-pipes) | 63: [Pipe Cli](#tipp-33-pipe-cli)
64: [Server Communication](#tipp-34-server-communication) | 65: [Load Files](#tipp-35-load-local-files)  | 66: [Http Error Handling](#tipp-36-http-error-handling)
67: [Authentication](#tipp-37-authentication) | 68: [Modularization](#tipp-38-modularization)  | 39: [Observable Creation](#tipp-39-observable-creation)
40: [Observable Enhanced](#tipp-40-observable-enhanced)  | 41: [Observable Unsubscribe](#tipp-41-observable-unsubscribe)  | 42: [Subject](#tipp-42-subject)
43: [Observable Operator](#tipp-43-observable-operator)  | 44: [Forms Basic](#tipp-44-forms-basic) | 45: [Forms Template Driven](#tipp-45-forms-template-driven)
46: [ViewChild](#tipp-46-view-child)  | 47: [Form Validation](#tipp-47-form-validation) | 48: [Local Ref](#tipp-48-local-ref)
49: [Local Ref](#tipp-19-local-ref) | 50: [Form Add Controls](#tipp-50-form-add-controls) | 51: [Change Forms](#tipp-51-change-forms)
52: [Reactive Approach](#tipp-52-reactive-approach)  | 53: [Quotes](#tipp-53-quotes) | 54:[Form Validation](#tipp-54-form-validation)
55: [Form Array](#tipp-55-form-array)  | 56: [Custom Validators](#tipp-26-custom-validators) | 57: [Async Validators](#tipp-57-async-validators)
58: [Form Methods](#tipp-58-form-methods) | 59: [Pattern Validator](#tipp-59-pattern-validator) | 60: [Pipes](#tipp-60-Pipes)

***

## Tipp 61 Parameterized Pipes
Pipes have several other handy features that can be accessed and come shipped within the angular package. One feature for pipes is, either if they are built in or self made that they can be parameterized. For example we can configure the **date pipe** by adding a parameter after the "colon":
```html
... | date:'fullDate'        // Will output another date format
```
If a pipe takes additional parameters we can separate the different parameters by colons. There are numerous more pipes which can be all seen on the following documentation: [https://angular.io/api?type=pipe](https://angular.io/api?type=pipe)

Furthermore, we are also able to combine pipes or chain them by adding another pipe symbol after a pipe. So for example in order to format a date and make all uppercase we could use something like this:
```html
... | date:'fullDate' | uppercase
```
The order might be important. So the general order is that it starts from left to right. The **date** pipe would be applied at first and then later the **uppercase** pipe would be applied to the output of the **date** pipe.

## Tipp 62 Custom Pipes
Sometimes we need to create our own pipe. So we create first a new file in our app folder and give it a descriptive name. Assume we want to make a pipe that shortens the inputs it's given (e.g. the word "hello" to "hel"). Next we create a simple class that is exported but needs to have one special method in order to make it usable as a pipe. Therefore, we add the interface `PipeTransform` to our class, which forces us to implement the transform() method. We also should add the @Pipe decorator, which gives important meta data for angular.
```javascript
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
    name: 'shorten'
})
export class ShortenPipe implements PipeTransform {
    transform(value: any) {
        if (value.length > 10) {
            return value.substr(0, 10) + ' ...';         // Return only first 10 characters
        } else {
            return value;        // Return the unchanged if it's not longer than 10 characters
        }
    }
}
```
In order to use the pipe we need to import it in our `app.module.ts` file, where we add it to the `declarations` array. So for pipes the following things are important. Add the Decorator, add the `transform` method and then add the pipe to the `declarations` module.

Now in order to make the pipe we created more dynamic, we add a second argument to our `transform` method which allows us to read the number of characters we want to show for the string. So we don't have to show always ten characters only.
```javascript
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
    name: 'shorten'
})
export class ShortenPipe implements PipeTransform {
    transform(value: any, limit: number) {
        if (value.length > limit) {
            return value.substr(0, limit) + ' ...';         // Return only first 10 characters
        } else {
            return value;        // Return the unchanged if it's not longer than 10 characters
        }
    }
}
```
This little change in the function declaration and usage allows the user to pass an argument to our pipe by using the ":" colon. To add more parameters we can add just another parameter to the method and pass them by colon separation.

## Tipp 63 Pipe Cli
A pipe can also be created by using the CLI and the following command:
```javascript
ng g p 'Name'
```
This will create a simple .ts file with all necessary stuff in order to make the pipe work and the given "Name" we passed at the command. We can use pipes not only on string interpolation but also on any output we get so for example in a `*ngFor`.

Angular is not rerunning the pipe whenever we add new data, which is the default behavior. Changing the input of the pipe will retrigger the calculation of the pipe, but changing the data alone will not take no effect. More precise - updating arrays or objects doesn't trigger a pipe. Of course it's possible to enforce the behavior of updating a pipe whenever the data is changed.
This can be done by adding a second parameter to the `@Pipe` decorator, which is called "**pure**" and needs to be set to `false`.

_**Special:**_
A special pipe is the `async` one, which helps us with handling asynchronous data. It helps us display data by string interpolation for example when the data arrives from a server or asynchronous. For example if we have a `promise` that returns a value after ten seconds we can use the async pipe to recognize a `promise` or `observable` and their finish so we can make use of the value.

## Tipp 64 Server Communication
In angular we often need to fetch data from a server or perform calculations in the backend - that's where we make use of the HTTP requests or AJAX requests. Angular is traditionally a SPA and normally the server would answer after a request with a new page. However, in angular a request that is triggered, answers only with a response to the same page and a `JSON` object as payload. 
_**Note:**_ A great sever backend is provided by Angular Firebase which allows us (even for free) to create a simulated server with databases we have access too and can share across multiple applications. The official URL is here: [https://angularfirebase.com/](https://angularfirebase.com/)

The built in angular HTTP Service can be injected into any service we use. Mostly the service we inject it into is a service our application uses to communicate with the server. This built in service enables us to send http requests and receive them. Each method we use has an `Observable` as response or creates it. The `Observable` wraps our configured request, for example, but is not sending it until we subscribe to it. Once we subscribe to the `Observable` of the http request, we receive the `response` or potential `error` from the server. 

If we want to create our own headers and not use the default ones, we are able to import the `Headers` class and create a object of it, which than get's sent with the http request.

## Tipp 65 Load Local Files
With http we can also do of course `GET` requests which returns a json object with which we can interact. The response of the `GET` query is also an `Observable` again which we need to subscribe to in order to get the data.

_**Note:**_ Method shown for Angular 6
The get method allows us also to create powerful data loading applications, where we can even load local files that are stored in our "**assets**" folder (needs to be there to get bundled on release. Also add it to the `angular.json` configuration) of our project. For this purpose let's suppose we have a file called "**weatherData.json**" and another file "**weatherData.csv**" in our folder. We can create a service, that fakes the request to a server by using the `HttpClient` Service and `HttpClientModule` (don't forget to add the module to the `imports` of your `app.module.ts`). So suppose we have our service here:
```javascript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable()
export class FileLoadingService {
   constructor(private http: HttpClient) {
        this.getJSON().subscribe(data => {
            console.log(data)
        });
    }
    
    // Method loads .json normally
    public getJSON(): Observable<any> {
        return this.http.get("./assets/weatherData.json");
    }

    // Method loads .csv using response type attribute
    public getCSV(): Observable<any> {
        return this.http.get("./assets/weatherData.csv", { responseType: "text" });
    }
}
```
The service above offers us two ways to load our data. One way is the simple one by using the `.json` formated data. But what if we have no `.json` formated data - well than we can use the other method which loads a `.csv` file by changing the response type. Normally the `HttpClient` service would expect a JSON object as return, so we can trick it kind of by using this second configuration argument. If we want to make use of our service and add the data in a component we just have to use Dependency Injection (DI) and call the method in our service:
```javascript
@Component({
    selector: 'mycmp',
    templateUrl: 'my.component.html',
    styleUrls: ['my.component.css']})export class MyComponent implements OnInit {
    constructor(
        private FileLoadingService: FileLoadingService
    ) { }

   ngOnInit(){
       this.fileLoadingService.getJSON().subscribe(data => {
            console.log(data)
        });
   }}
```
This will load our data in our component and we have access to it like it's a normal object. The method can also be applied to all other file types that are able to load and process.

## Tipp 66 Http Error Handling
Error handling in http requests is also possible of course and should be implemented anyway in order to secure the requests. Let's suppose we make a `.get()` request to any server. We can also add another `Observable` transformation where which deals with error handling. So we can apply several catch functions that trigger once an error occurs. However, each transformation function expects an `Observable` to be returned, as we are subscribing to it. So if the error operator we are using isn't wrapping our return in an `Observable`, we have to to this our self. We can even use the `Observable.throw()` method to throw custom messages or objects. The overall conclusion is that we can do some centralized error handling in our application during http requests.

## Tipp 67 Authentication
Authentication in SPA applications needs to be viewed from a different perspective than a "traditional" web app or "full stack" one. In a traditional approach we have a **Client** and a **Server** as well but we have a very strong connection between them. 

**_Traditional Web App:_**
The views the user is seeing is dynamically generated by the server (e.g. templating engines). If we want to authenticate here the client normally sends the authentication to the server where the server validates the information and checks it in the database. If it is valid the sever will create a session that is stored on the server so basically the server remembers the client (once authenticated). The client will only gain the session cookie, which mainly contains the id of the session for later requests where it can be used. For example if we want to access sensible infromation from the client, the server can check if the cookie is valid.

_**SPA:**_
In a single page application we don't have this strong connection between the client and the server. We might reach out to a backend from time to time but most of the stuff is handled on the client side. The server may be a REST API which doesn't remember each client. So if we want to authenticate we still have to send the authentication info and we will check in the database if it's valid. However, it won't create a session of the authentication was successful (because the server doesn't communicate that often with the client). To still make an authentication possible and stable over several changing views or requests, the server will send back a **json web token**, which encodes some information about the authenticated user. Furthermore, this token is hashed with a certain algorithm and certain secret that is only known to the server. The client has this token and can access a resource on the server that is protected by simply attaching the token to the request. For more information about the tokens reach out to the following website: [https://jwt.io/](https://jwt.io/)

## Tipp 68 Modularization
Modules are very powerful and helpful for example in order to reduce the application size or optimize it. Typically we have a couple of components, directives, etc. that are registered in a module. In an Angular application it's normally the app.module.ts where the registering happens. Of course we can split it into multiple modules and not only one. The idea behind modules is to make clear what we need like for example services or components. Angular doesn't load every file from our project directory. Only those that we tell Angular to load.

## Tipp 69 Feature Modules
Feature Modules are used to cluster components and everything that belongs to it in it's own module. We gain no performance boost by that or any other significant enhancements except a cleaner `app.module.ts` file. Of course Feature Modules can also be used to increase the performance and speed up the application. It's important to add in every Feature Module inside the "**imports**" array the "**CommonModule**" which gives us access to common directives like `*ngFor` for example inside our Feature Module. It's of course not always needed, however, it's a good practice cause chances are pretty high that every Feature Module needs those common functionalities.
If we register routes that belong to this Feature Module in a separate routing module we need to use the method `.forChild()` instead of `.forRoot()` when registering them. The `.forRoot()` method is only reserved to the `app.module.ts` or the root module and otherwise we should use the `.forChild()` method to register new routes.


## Tipp 70 Shared Modules
Shared Modules are another awesome feature of angular. Suppose we are having an app module with two feature modules for example. In those two feature modules we have a directive that is used in both (shared between them). We can put this directive into a shared module which basically is a module that only contains something that is shared across multiple modules. **Note:** Services need to be provided only once in the main module to make them available to all sub modules.

## Tipp 71 Load By Selector
It's possible to load components by a selector instead of using routing. Normally we need to import a components type or reference in order to route to it. For routing it's not important to declare the component in the same module as the routes are. It's just important to declare the component anywhere in our application before we are able to visit the route (e.g. through a link). To load components by selector which is a very basic functionality, we need to declare the component int the same module where our other component is and we want to use it. So for example we have our `app.component.html` and we want to use the `shopping-list.component.ts` selector (`<app-shopping-list></app-shopping-list>`) inside our `app.component.html`. Then we need to declare the **ShoppingListComponent** inside the route module where normally our app.component lives. The other way would be to import another module that exports our **ShoppingListComponent**.

## Tipp 72 Lazy Loading
Another interesting term is "Lazy Loading": This means for example we have a root route with some child routes. In our root router module we register the routes with the `.forRoot()` method. Furthermore, we have a feature module with it's own router module (a child router basically). So if a user is not visiting the routes or doesn't need them, angular will still download the whole bundle and provide it for occasions where the user might visit the routes in the child router. However, that means that a lot of the code might never be used and thats when Lazy Loading comes into play. It allows us to load things only when needed. In our example we would be able to load our feature module only when we visit the specific route. In order to add a route that is lazy loading we have to add the property `loadChildern`, which expects a `string` as argument. The string argument should be the module that will be lazy loaded or more precisely the relative path as well as the class name of the module which is added to the relative file path after a "#".

## Tipp 73 Services Injection
For services a "**Root Injector**" is created that contains the services at the time the application starts. It contains one instance of any service that is registered. All services we provide in our modules are registered in the root injector and we use the same instance for all services. Now imagine if we would inject a service into a lazy loaded feature module, it would also use this root injector that is created at the launch of the application. However if we load a lazy loaded module that has the same service which is already declared in another module or root module declared in it's providers array, angular will create a "**Child Injector**" of this service (a new instance now). So the lazy loaded module and it's components will have a different instance of the same service.
The next level of encapsulation would be the "**Modul Scope**" which would provide the service inside the component only. We can do this by passing the service to the providers array of the component where we want it to inject to.
However, a shared module that has the service specified should be avoided if it's already specified in the app module for example or a feature module. Because if we use the same service for example in our main component and then later in a lazy loaded module and both via the shared module we would get a child instance of the service in the lazy module. That is the common behavior of angular. So basically "_**NEVER provide a service in a shared module**_".

![Angular Injection](https://github.com/doomsayer2/hello-world/blob/master/AngularInjection.png)

## Tipp 74 Clean Module
The `app.module.ts` should be as clean as possible. In order to achieve this we can use the concept of "**Core Modules**" according to the other methods we have previously seen. The method basically wraps all components, directives, etc. inside a `core.module.ts` file that are only used by the root component. The core module should than be imported only by the root module and therefore we can declare there also all services that should be available across the application.

## Tipp 75 Compilation Optimization
Another big advantage that we can gain for our app is the compilation optimization. There are basically 2 ways or types of compilation:
* Just-in-Time Compilation (**JIT**)
* Ahead-of-Time Compilation (**AOT**)
Compiling the code means that angular will compile the templates. So angular will parse the html files and compiles the html code into JavaScript code. The main reason angular does this is that accessing JavaScript is faster than accessing the DOM. This compilation can be done in 2 different places as mentioned above.

**JIT**: Is the default configuration where we develop our code and then we ship it or make it production ready and watch for changes for example. Later on we view it in the browser where the app gets downloaded or the whole source codes gets downloaded. Once its downloaded angular bootstraps the application and parses and compiles all the templates to JavaScript. The disadvantage here is that the compilation could be done earlier if we let angular do it.

**AOT**: In this approach we still have the development of our code, but than we allow angular to compile the templates immediately. Because if we are done developing our templates angular can parse and compile them to JavaScript. After the compilation we ship it to the production and then view it in the browser by downloading the app in the browser. The advantages of this approach are:
* _Faster Startup_ as parsing and compilation doesn't happen in browser
* _Templates get checked_ during development (errors we would get in the JavaScript console are detected earlier)
* _Smaller File Size_ as unused features will be stripped out and the compiler itself isn't shipped with the production mode

Beside that angular further reduces the file size by stripping out unused code we normally get offered by the default angular framework. To enable the AOT we just have to build our application by using the following command:
```javascript
ng build --prod
```

***
[<img align="right" src="https://github.com/doomsayer2/hello-world/blob/master/back-to-top.png" width="50px">](#)
# [Part 4 --> Click](#)


