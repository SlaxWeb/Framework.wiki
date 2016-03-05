# SlaxWeb Framework

SlaxWeb Framework(framework from now on) aims to be a fast and simple platform
to develop web applications. Fast in the means of application performance, and
not necessarily in the terms of fast development.

The framework is going to be developed in the PHP programming language, and will
use other, ready components, as well as those self written. Those components
will not get a full description in this document, but will provide links to
documentation or source for further reading.

## 0 Table of Contents

* [Requirements](#1-requirements)
* [Installation and configurability/scalability](#2-installation-and-configurabilityscalability)
    * [Framework components](#21-framework-components)
* [Dependency Injection Container Pattern](#3-dependency-injection-container-pattern)
* [MVC is preferred, but not required](#4-mvc-is-referred-but-not-required)
* [Bootstrap](#5-bootstrap)
* [Config](#6-config)
    * [SlaxWeb\Config\Handler](#61-slaxwebconfighandler)
    * [SlaxWeb\Config\HandlerInterface](#62-slaxwebconfigconfighandlerinterface)
    * [SlaxWeb\Config\*Handler](#63-slaxwebconfighandler)
        * [SlaxWeb\Config\PhpHandler](#631-slaxwebconfigphphandler)
        * [SlaxWeb\Config\YamlHandler](#632-slaxwebconfigyamlhandler)
        * [Slaxweb\Config\XmlHandler](#633-slaxwebconfigxmlhandler)
    * [SlaxWeb\Config\Container](#64-slaxwebconfigcontainer)
    * [SlaxWeb\Config\ServiceProvider](#65-slaxwebconfigserviceprovider)
* [Logger](#7-logger)
* [Hooks](#8-hooks)
    * [The loader](#81-the-loader)
    * [The container](#82-the-container)
    * [The executor](#83-the-executor)
* [Router](#9-router)
    * [Route](#91-route)
    * [Container](#92-container)
    * [Request](#93-request)
    * [Processor](#94-processor)
* [How the core fits together](#10-how-the-core-fits-together)

## 1 Requirements

The framework has the following requirements:
* configurable/scalable
* dependency injection container pattern for framework code
* MVC is preferred, but not required
* support for multiple database engines
* PHP 7
* composer

## 2 Installation and configurability/scalability

Installation of the framework must be done through the composer 'create-project'
option, and it should install only the base of the framework. The framework must
also provide an executable for further configuration/scaling of the framework
it self. Configuration in the terms of, which further components should be
installed for the framework and incorporated into the core. This executable
must provide a way to install and remove those components.

### 2.1 Framework components

1. Bootstrap
2. Config
3. Logger
4. Hooks
5. Router

Above components are the bare minimum components for the framework to work, the
ones below are optional.
6. View
7. Database
8. Session (recommends Database)
9. Former (requires Database)
10. CRUD (requires View, Database and Former)
11. Login (requires View, Database and Session)
12. Translation

All the components are explained further in the document.

## 3 Dependency Injection Container Pattern

The Framework code must use a Dependency Injection Container, or DIC for short,
to manage dependencies across the application. The DIC will not be developed,
but the [Pimple DIC](http://pimple.sensiolabs.org/) will be re-used.

## 4 MVC is preferred, but not required

MVC pattern for user application code is preferred but must not be required.
This part is up to the user how he or she wants to develop his or her
application. However, the optional components, especially the View, Former,
CRUD, and Login components are to be developed for the MVC pattern.

The Framework must also provide the MVC directory structure upon installation.

## 5 Bootstrap

Bootstrap is the main component of the framework, and it must also extend the
Pimple DIC. The bootstrap is responsible for starting the user application, with
the help of the Router component, and providing a dependency injection
container, it is also responsible for instantiating all other components, and
exposing them to the DIC through their providers. It must load user defined
providers, routes, user hook definitions, and most importantly, the
configuration files.

To satisfy the above description, the Bootstrap component will be comprised of
following classes and files:
* SlaxWeb\Application class
* index.php

When the bootstrap package is installed, it must copy the main index.php to the
public directory. The index.php file requires the composer autoloader, and sets
all required properties in to the DIC, and instantiates the Application class.
It then proceeds by registering the following providers:
* SlaxWeb\Config\ServiceProvider
* SlaxWeb\Logger\ServiceProvider
* SlaxWeb\Hooks\ServiceProvider
* SlaxWeb\Router\ServiceProvider

It is important that all required properties and services are set, prior to
calling the **init** method of the Application class. The **init** method, loads
all the required configuration files, hook definitions, and registers all other
providers with the DIC.

After **init** has finished executing, **run** method can be called, which will
process the request with the help of the router. After the route has been fully
processed, and user code has finished executing, **send** method must be called
on the Response class.

## 6 Config

Config component of the Framework is one of the main components, and is required
for the Framework to function. The Config module must provide the *ArrayAccess*
functionality, for simplified access to configuration items. The class providing
this functionality must be exposed to the DIC through a provider which
implements the Pimple\ServiceProviderInterface.

The Config component provides the following abstract classes:
* SlaxWeb\Config\Handler

The following interfaces:
* SlaxWeb\Config\HandlerInterface

And the following classes:
* SlaxWeb\Config\Container
* SlaxWeb\Config\PhpHandler
* SlaxWeb\Config\YamlHandler
* SlaxWeb\Config\XmlHandler
* SlaxWeb\Config\ServiceProvider

Please refer to the **config-uml.png** image.

### 6.1 Slaxweb\Config\Handler

The abstract class defines the following methods:
* load
* get
* set
* unset
* exists

Only the **load** method must be defined in the extending class, as this is the
method that will mostly differ between types of handlers. The **load** method
must load and parse configuration items, and set them to the **\_configValues**
internal container.

The other methods are defined in the abstract class, as they will mostly have
the same functionality. Should a specific handler require specific operation, it
must override those methods.

### 6.2 SlaxWeb\Config\HandlerInterface

The Slaxweb\HandlerInterface defines all the methods that are found in the
SlaxWeb\Config\Handler abstract class. The Config class also type hints to this
interface, so all configuration handlers must implement it, either directly or
through the extension of the SlaxWeb\Config\Handler abstract class.

The handler interface class also provides the following constants:
* **CONFIG_LOADED** - when the configuration is successfully loaded and parsed
* **CONFIG_PARSE_ERROR** - when the configuration is successfully loaded, but an
error occured while parsing
* **CONFIG_RESOURCE_NOT_FOUND** - when the configuration resource provided does
not exist

The above constants are used as return values in the
SlaxWeb\Config\Handler **load** method.

### 6.3 SlaxWeb\Config\\\*Handler

The SlaxWeb\Config\\\*Handler classes must extend the
SlaxWeb\Config\Handler abstract class, which implements the
Slaxweb\HandlerInterface, because the SlaxWeb\Config\Container class depends
on a class that implements this interface to provide methods for manipulating
configuration values.

Additional class properties:
* \_configValues - array

#### 6.3.1 SlaxWeb\Config\PhpHandler

The SlaxWeb\Config\PhpHandler simply requires the configuration file it receives
as input to the **load** method. After the file has been loaded, it must parse
all the configuration values, and store them in the \_configValues property.

#### 6.3.2 SlaxWeb\Config\YamlHandler

The SlaxWeb\Config\YamlHandler depends on the Symfony\Component\Yaml\Yaml class
and uses it to parse the Yaml configuration files. Since the
Symfony\Component\Yaml\Yaml provides only static methods, an instance of it can
not be injected into the SlaxWeb\Config\YamlHandler. Instead the handler must
check for availability of the Symfony\Component\Yaml\Yaml class, and throw an
exception if it is not available.

The **load** method of the handler reads the contents of the provided file, and
forwards it to the **\_parse** method, where the Symfony\Component\Yaml\Yaml
class parses the contents, and assigns it to the **\_configValues** property.

#### 6.3.3 SlaxWeb\Config\XmlHandler

The SlaxWeb\Config\XmlHandler depends on the Desperado\XmlBundle\Model\XmlReader
class, and uses it to parse the XML configuration files. An instance of the XML
service class must be injected into the handler.

The **load** method reads the contents of the received file, and passes it on
to the **\_parse** method, which then uses the
Desperado\XmlBundle\Model\XmlReader class to parse it, and store the parsed
values into the **\_configValues** property.

### 6.4 SlaxWeb\Config\Container

The SlaxWeb\Config\Container class depends on a configuration handler class that
implements the SlaxWeb\Config\HandlerInterface, which defines method for
loading, retrieving, setting, and removing of configuration values.

The SlaxWeb\Config\Container class must provide **ArrayAccess** functionality,
as it is the primary way of getting, setting, and removing configuration values
from the handler.

Along with ArrayAccess it also provides the following method:
* load

And the following properties:
* \_configLocation

The **load** method simply forwards to the handlers **load** method, and it must
receive the configuration file name.

When the SlaxWeb\Config\Container class is instantiated, it must receive the
absolute path to the configuration files, as it will use this path throughout
the runtime to read and parse those configuration files.

The SlaxWeb\Config\Container class also provides the constants for the Provider
and Factory input, so the correct configuration handler is instantiated:
* **PHP_CONFIG_HANDLER**
* **XML_CONFIG_HANDLER**
* **YAML_CONFIG_HANDLER**

### 6.5 SlaxWeb\Config\ServiceProvider

The Config component must also provide a SlaxWeb\Config\ServiceProvider, the one
that glues everything together, and exposes the component to the DIC. The
ServiceProvider defines the following services:
* config.service
* configHandler.service

The *configHandler.service* defines the correct configuration handler, based on
the *configHandler* container property which must be defined prior to this
service being used. This service is in use by the *config.service*, as it
injects the object returned by this service to the SlaxWeb\Config\Container
class.

The *configResourceLocation* container property must also be set prior to using
the *config.service*, as it is used when instantiation the
SlaxWeb\Config\Container class. It must hold a valid path to the configuration
resource location.

## 7 Logger

The Logger is also one of the bare minimum components required for normal
operation of the Framework. While it may not provide any functionality that is
required to run the Framework, but it provides the developer a tool that makes
debugging available at all. Since there already is a perfect tool for logging,
SlaxWeb will not provide any special functionality for a logger, but just reuse
the Monolog logger. The Logger component only provides a service provider, that
will expose it to the DIC.

## 8 Hooks

The Hooks component is also one of the main components of the SlaxWeb\Framework,
it provides functionality for executing arbitrary code, throughout the core
framework process, as well as provide the user the possibility to run arbitrary
code in the application process.

Hooks component must expose itself as a service to the Pimple\Container DIC, and
consists of the following classes:
* SlaxWeb\Hooks\Container
* SlaxWeb\Hooks\Hook

Hooks component is comprised of three main parts:
* The loader, which loads user hook definitions
* The container, which holds the user definitions of hooks
* The executor, which executes use definitions when a hook point is executed

A Hook must have a unique name, otherwise it may lead to same user definitions
get executed in two different points of the normal application execution. Same
hook may however hold multiple user definitions. A user definition is a callable
that gets executed, when the executor is called with the hook name as the
parameter. If the callable returns anything else than null, this value will be
returned to the caller of the hook executor. If multiple definitions return some
values, then all values will be returned as an array.

The executor will create an array with an instance of itself and the received
parameters, and inject this into the hook definition. The hook definition may
call a Hooks class method, that will stop further execution of hook definitions
for that particular hook.

The Hook component must also log every action with the logger that must be
provided to it at instantiation.

### 8.1 The loader

The loader is a method, that retrieves a user definition as input, and stores it
in the protected property.

### 8.2 The container

The container is basically just an internal protected property that holds the
hooks user definitions.

### 8.3 The executor

The executor is a prepared method in the Hooks class, that takes the name of the
hook as an input parameter, and it loads all user definitions for that hook from
the container, and calls the callable one after another, in a FIFO fashion.

## 9 Router

The Router is one of the most important components of the whole framework, due
to its role. Without the router, an incoming request could not be handled by the
right user code, and this is exactly what the Router component does. Routes the
incoming request to the correct user code, with the Request and the Response
classes.

The Router component re-uses the **Symfony\Component\HttpFoundation** component,
more specifically, its **Request** and **Response** classes. The Route class
must receive both classes as dependency when instantiating, as it uses the data
provided by the Request class to successfully identify the incoming request and
route it.

The Router component provides the following classes:
* Route
* Container
* Request
* Processor

The Processor and Container classes must log every action, for a more detailed
list on what needs to be logged, please refer to the section of each class
below.

### 9.1 Route

The **SlaxWeb\Router\Route** class is used to define a Route and it must hold
the following data:
* URI exact name or regular expression
* Request method(GET, POST, PUT, DELETE, CLI, ANY)
* Action - callable

It must provide magic **__get** and magic **__set** methods, for setting and
retrieval of Route definitions.

### 9.2 Container

The **SlaxWeb\Router\Container** class provides a method for loading new Routes
into the Container, which stores said Routes in an internal protected property.
The Route must be of type **SlaxWeb\Router\Route**. The container must also
provide a method to retrieve Routes from the internal protected property.

The Container must log in the *INFO* log level when it is initialized, and when
a Route is added, with all the parameters of the Route. When an Exception is
thrown, it must also log in the *ERROR* log level.

### 9.3 Request

The **SlaxWeb\Router\Request** class is a child of the
**Symfony\Component\HttpFoundation\Request**, only to provide extra
functionality to add more query parameters into the **Request** object, if the
Router finds more parameters in the URI. It must provide an **addQuery** method
which must accept an array of the query parameters.

### 9.4 Processor

The **SlaxWeb\Router\Processor** class is responsible for finding the correct
route definition for retrieved request through URI matching. In order to achieve
this it depends on the following classes:
* Container
* Request
* Config
* Hooks
* Logger

URI matching is always done with regular expressions, and ^(regex start of
string), and $(regex end of string) are automatically inserted into the URI part
of the route, as it is the main component against which the request is checked
if it matches. All standard pecl regexp rules apply. Forward slashes do not need
to be escaped, as tilde(~) characters are used as delimiters.

The Router also provides two special regex matching elements:
* [:params:]
* [:named:]

The **[:params:]** element gets translated to a any char, one-to-unlimited
non-greedy(.+?) in a capturing group. Everything in that capturing group is then
split up by forward slashes, and each part is a parameter that gets injected
into the Request class objects, which the user code can later access.

The **[:named:]** element does the same as **[:params:]**, except that when the
matching string is split by forward slashes, every odd item is the name of the
parameter, and every even item is the value of the parameter.

The parameters from **[:named:]** are to be directly injected into the
**Request** object, but the **[:params:]** parameters need to be injected as the
whole array into query parameters with the key name *parameters*.

If the URI part of the route matches the URI part of the Request, the Processor
checks if the Request method is the same as in the route definition. If those do
not match, then that Route is not a complete match, and must not be executed.
But the next one in line must be checked.

When a perfect match is found, the callable of that Route is returned to the
caller. If no match is found, then the Processor must throw an Exception.

The Router also defines the following Hooks points:
* router.before.init
* router.after.init
* router.before.process
* router.after.process
* router.matchFound

The Processor class must log to the *INFO* log level when it is initialized,
when a Request is received for processing, when a Route match is found, and when
the route has finished executing. It must log to *DEBUG* level with debug
information when it receives the Request, when the Route did not match. The
Processor must also log to the *ERROR* log level when no Route could be matched
to the Request.

## 10 How the core fits together

For a chart how the core components fit together, please refer to the image
bellow:
![Core Framework Components Flow Chart](https://www.dropbox.com/s/71xmn44tan0k5xb/flow.png?raw=1)
