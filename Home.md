# The Problems(s) AngularJS is Trying to solve

1. Complexity of managing DOM , HTML , Data and the Logic

# Model, View, Whatever  ( MV*)

*     Model - is the data ( in js its variable )
*     View  - HTML
*     Model, View and something that binds them, this something can be called as Controllers, View Models Whatever.

# Custom Attributes 

    AngularJS have list of custom html attributes. Eg, ng-repeat, ng-if, ng-class etc ...

# The Global Namespace 

 *   When building reusable, extensible, complex web app global namespace is very important concept
 *   AngularJS make this fundamental part of it structure. AngularJS framework structure concept goal is 
     not to polluting the  global namespace. Variables and functions don't colloid with other codes. 

# Modules, Apps and Controllers 

*   AngularJS enables you to control the DOM via modules, apps, controllers -- all without polluting the global
    namespace
*   We will be putting only one variable in the global namespace which is our App or application,
*   AngularJS provides a global angular object.  Inside this object there are lot of methods available. One such method is module.
*  The angular.module is a global place for creating, registering and retrieving Angular modules. All modules (angular core or 3rd party) that should be available to an application must be registered using this mechanism.
* A module is a collection of services, directives, controllers, filters, and configuration information. angular.module is used to configure the $injector.   
      Eg : var myApp = angular.module('myApp', []);  // module('takes a name' , dependency );


# References : 

 * The angularjs module system -  http://blog.jorgenschaefer.de/2014/04/the-angularjs-module-system.html




     
   