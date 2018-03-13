<p align="center"><img src="https://github.com/doomsayer2/hello-world/blob/master/angular-5-training-in-chennai.png" width="180"></p>

```javascript
Angular is a framework for building client applications in HTML and JavaScript, 
or by using a language like TypeScript, which ultimately compiles to JavaScript.
```
There are numerous other great websites and tutorials available that help you diving into Angular further more. Angular is a fantastic framework that lets us create powerful desktop or mobile applications. Even cross hybrid development is possible. This wiki won't give an introduction to Angular or Angular 5 or the features and enhancements. However, I will give some basic tipps, I collected over the past years and months. Most of them are applyable to Angular 5 and all other versions. If there is a specific version feature it will be marked.


### Navigation:

Tipp Nr.: | Tipp Nr.: | Tipp Nr.:
--- | --- | ---
1: [Basic Boilerplate](#tipp-1-basic-boilerplate)  | 2: [Components Structure](#tipp-2-components-structure) | 3:
4:  | 5:  | 6:
7:  | 8:  | 9:
10:  | 11:  | 12:
13:  | 14:  | 15:
16:  | 17:  | 18:
19:  | 20:  | 21:
22:  | 23:  | 24:
25:  | 26:  | 27:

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
