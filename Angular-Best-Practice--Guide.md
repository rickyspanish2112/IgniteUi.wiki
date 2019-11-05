Described below are a set of recommended best practices for creating an Angular application. A complete guide to best practice can be found at: [Angular Style Guide](https://angular.io/guide/styleguide)

Remember **LIFT**
* Located code quickly 
* Identify code at a glance
* Flattest structure possible 
* Try to be dry (don't reuse code)

### Locate code quickly

* Consider using the Angular CLI as this will use some best practices out of the box!
* As rule of thumb, never have more than 7 files in 1 folder.
* Split files by feature area. E.g. 
* CDS Declaration
* CRM
* NCTS

* If your HTML or CSS are more then 3 lines consider extracting from the component file
* Only use one component per file

### Identify code at a glance
Use CLI as this will use best practice in terms of file/folder naming conventions.
Example files names: 
* Component files should be names <file name>.component.ts
* Service files should be named <file name>.service.ts
* Pipes files should be named <file name>.pipe.ts

### Flattest structure possible

### Single Responsibility Principle
Use "Single responsible principle" coined by @UncleBobMartin :)

For example a component should have no concept of how to retrieve data from a specific endpoint. This should be the responsibility of the service. The component  should just invoke a service to retrieve the data.

### Try to be dry (don't reuse code)
This basically means abstract complex logic into its own class which can be used in multiple places throughout the app. Don't duplicate code.

### Symbol Naming
* Make class and file names the same 
* Class names are Pascal case
* Properties and Methods should be lower camel case
* Constants should be camel case

### Imports
* Put 3rd party imports first and any local imports below
E.g
* import { NgModule } from '@angular/core';  ->  _Third Party import_
* import { SharedModule } from 'src/app/shared/shared.module';  -> _Local import_
* import { HeaderComponent } from './header/header.component';  -> _Local import_


### Immutability
Use this wherever possible to avoid unexpected changes. For example, when updating and object use the Object.assign method to make a copy of the original object then use the .contact function to update update the original object with the new data:
E.g

`enroll(classId){
this.currentUser = Object.assign({}, this.currentUser,
{classes: this.currentUser.classes.concat(classId)});}`
   
The above code makes a copy of the classes array object then adds the new classId and returns the new classes array it has not updated the original classes array 

### Recommended Modules
Core Module - 
* Should contain any shared singleton services that are shared across multiple modules in the App.
* The core module should also contain any app-level components.

Shared Module
* The shared module should contain any shared components, directives, and pipes. A good example of a shared component would be a loading spinner component, if that component is used throughout the application.

Feature Module
* These are modules that are used to group together feature-level services, components, directives, and pipes.
As an example of this the following could be described as feature modules:
* CDS-Declaration
* CRM
* Job Costing

### Prefixing Component selectors
These should be declared using sensible prefixes, for example:
Components within the core module, could be prefixed with _'helios'_ denoting this module relates to the entire App. Components relating to a CDS Declaration could be prefixed as _'cdsDec'_

**Example**
* helios-nav-bar
* cdsDec-header

### Ordering Properties, Functions, Fields, Lifecycle Hooks, etc.

1. Properties
2. Functions
3. Lifecycle hooks

Place public members before private members
_Note: members are public by default so add private key word to private methods!

### Services
Consider always using the 'Injectable' decorator even if nothing is currently being injected as you may forget to add the decorator at a later stage.

Only register services where needed, for example if a service is needed throughout the app register in the Core module. If the service is only required in a feature module register it there. Technically all modules are registered in the App Module but it makes for a better design pattern to register services this way.

### Performance 

AOT: Use Angular CLI as this helps with performance as it utilises such things as Ahead of Time compiler (AOT)

Lazy Loading Feature Modules: Best practice recommends you lazy load Feature Modules and only eagerly load modules that are needed when page first loads. This is achieved by adding Child Routes to modules where needed.

Bundle sizes: Keep an eye on Bundle sizes. This can be achieved by using tools like Source Map. This will generate a map of your bundles in a web page.
Things to consider when importing features into your components.
Only import the required feature needed, so for example when using RXJS don't import the whole package if you're only using a couple if its operators.

E.g {Observable, Subject} from 'rxjs/RX'

Instead just import the required feature

E.g {Observable} from 'rxjs/Observable' and {Subject} from 'rxjs/Subject'

Pipes: Never use in-pure pipes as this can be expensive. An in-pure pipe is any pipe where the 'pure' directive is set to false. 

For sorting data in a grid for example, consider either sorting the code in the component or making the pipe 'pure' using immutability.