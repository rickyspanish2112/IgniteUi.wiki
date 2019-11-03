Remember **LIFT**
* Located code quickly 
* Identify code at a glance
* Flattest structure possible 
* Try to be dry (don't reuse code)

_Consider using the Angular CLI as this will use best practice out of the box!_

As rule of thumb, never have more than 7 files in 1 folder

#### Locate code quickly
Split files by feature area
I.e. Have a folders for: 
* CDS Declaration
* CRM
* NCTS

_Only use one component per file_

#### Identify code at a glance
Use CLI as this will use best practice in terms of file/folder naming conventions.
Example files names: 
* Component files should be names <file name>.component.ts
* Service files should be named <file name>.service.ts

#### Flattest structure possible

#### Single Responsibility Principle
Use "Single responsible principle" coined by @UncleBobMartin :)

#### Symbol Naming
Make class and file names the same 
Class names are Pascal case
Properties and Methods should be lower camel case
Constants should be camel case

Imports
* Put 3rd party imports at first and any local imports below

Immutability
Use this wherever possible to avoid unexpected changes. For example, when updating and object use the Object.assign method to make a copy of the original object then use the .contact function to update update the original object with the new data:
E.g

`enroll(classId){
this.currentUser = Object.assign({}, this.currentUser,
{classes: this.currentUser.classes.concat(classId)});}`
   
The above code makes a copy of the classes array object then adds the new classId and returns the new classes array it has not updated the original classes array 

#### Recommended Modules
Core Module - 
* Should contain any shared singleton services that are shared across multiple modules in the App.
* The core module should also contain any app-level components.

Shared Module
* The shared module should contain any shared components, directives, and pipes. A good example of a shared component would be a loading spinner component, if that component is used throughout the application.

Feature Module
* These are modules that are used to group together feature-level services, components, directives, and pipes.

#### Prefixing Component selectors
These should be declared using sensible prefixes, for example:
Components within the core module, could be prefixed with _'helios'_ denoting this module relates to the entire App. Components relating to a CDS Declaration could be prefixed as _'cdsDec'_

**Example**
* helios-nav-bar
* cdsDec-header


#### Try to be dry (don't reuse code)

