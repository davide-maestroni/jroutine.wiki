####5.9.0

* Updated dependency

####5.8.0

* Updated dependency

####5.7.0

* Documentation review

####5.6.0

* Added LogLevel annotation

####5.5.0

* Fixed discovery of target method
* Fixed Alias annotation validatio
* Re-factory of share annotation: now it supports a list of strings identifying the shared fields
* Moved invocation mode selection to a dedicate annotation (Invoke)
* Added annotations enabling the specialized configuration of a routine wrapping a method

####5.4.0

* Added generics to invocation target classes

####5.3.0

* Added isEmpty() method to Channel interface
* Some classes and methods have been renamed

####5.2.0

* Updated dependency version

####5.1.0

* Renamed base package to _com.github.dm_
* Introduced routine builder targets
* Added support for proxy method returning the wrapping routine
* Fixed recycling of invocation instances

####4.2.0

* Updated dependency version

####4.1.0

* TransportChannel directly implements both input and output channels
* OutputChannel now implements an iterator
* Only routine exceptions are passed through channels and invocations
* Separated deadlock and timeout exception

####4.0.1

* Fixed documentation

####4.0.0

* Added support for @Inputs and @Priority annotations
* Dynamic sorting of channel inputs
* Bug fixing

####3.1.0

* Moved annotations to Proxy module
* Added support for generated class name and package customization

####3.0.0

* Initial release