# SlaxWeb Framework

SlaxWeb Framework(Framework from now on) aims to be a fast and simple platform
to develop web applications. Fast in the means of application performance, and
in the terms of fast development. Simplicity is provided through configurability
of the Framework. The Framework does not force components on you, even when some
are installed by default, you may still choose to use a different component to
get your work done.

The Framework is developed in the PHP 7.0 programming language, and uses other,
ready components, as well as those self written. Those components will not get a
full description in this document, but will provide links to documentation or
source for further reading.

This document does not provide usage help, for this please refer to the User
Documentation.

## 0 Table of Contents

* [Requirements](#1-requirements)
* [Installation and configurability/scalability](#2-installation-and-configurabilityscalability)
    * [Framework components](#21-framework-components)
* [Dependency Injection Container Pattern](#3-dependency-injection-container-pattern)
* [MVC is preferred, but not required](#4-mvc-is-referred-but-not-required)
* [Framework](#5-framework)
    * [Directory Structure](#51-directory-structure)
    * [Configuration files](#52-configuration-files)
* [Bootstrap](#6-bootstrap)
    * [Executing user code](#61-executing-user-code)
    * [Handling Route Not Found](#62-handling-route-not-found)
    * [Registering additional providers](#63-registering-additional-providers)
* [Config](#7-config)
    * [SlaxWeb\Config\Handler](#71-slaxwebconfighandler)
    * [SlaxWeb\Config\HandlerInterface](#72-slaxwebconfigconfighandlerinterface)
    * [SlaxWeb\Config\\\*Handler](#73-slaxwebconfighandler)
        * [SlaxWeb\Config\PhpHandler](#731-slaxwebconfigphphandler)
        * [SlaxWeb\Config\YamlHandler](#732-slaxwebconfigyamlhandler)
        * [Slaxweb\Config\XmlHandler](#733-slaxwebconfigxmlhandler)
    * [SlaxWeb\Config\Container](#74-slaxwebconfigcontainer)
    * [SlaxWeb\Config\ServiceProvider](#75-slaxwebconfigserviceprovider)
* [Logger](#8-logger)
    * [Logger Service Provider and Factory](#81-logger-service-provider-and-factory)
* [Hooks](#9-hooks)
    * [The loader](#91-the-loader)
    * [The container](#92-the-container)
    * [The executor](#93-the-executor)
* [Router](#10-router)
    * [Route](#101-route)
    * [Container](#102-container)
    * [Request](#103-request)
    * [Dispatcher](#104-dispatcher)
    * [Special Route Elements](#105-special-route-elements)
        * [[:params:] Element](#1051-params-element)
        * [[:named:] Element](#1052-named-element)
* [How the core fits together](#11-how-the-core-fits-together)
* [Slaxer](#12-slaxer)
    * [Install Component Command](#121-install-component-command)
* [Output](#13-output)
* [Application Server](#14-application-server)
    * [Server Command](#141-server-command)
* [View](#15-view)
* [Cache](#16-cache)
    * [Query cache](#161-query-cache)

## 1 Requirements

The Framework has the following requirements:
* configurable/scalable
* dependency injection container pattern for Framework code
* user code - MVC is preferred, but not required
* support for multiple database engines
* PHP 7
* composer

Those are not requirements to run the Framework, but requirements for further
development of the Framework. Your work on the Framework needs to comply with
the above requirements.

## 2 Installation and configurability/scalability

The Framework can only be installed through compose *create-project* command,
and it must install only the base components(see
[2.1 Framework components](#21-framework-components)). The Framework provides
the **slaxer**(pronounced *slacker*) executable, which provides functionality to
install further components. When a component is installed, its provider must be
registered by the Framework automatically. Full documentation on Slaxer can be
found below.

The Framework also provides a simple to use interface to add other 3rd party
components into itself, and expose them to the Dependency Injection Container.

### 2.1 Framework components

1. Bootstrap
2. Config
3. Logger
4. Hooks
5. Router
6. Slaxer
7. *Output*

Above components are the bare minimum components for the Framework to work, the
ones below are optional.

8. Application Server - Experimental
9. View
10. Database
11. Session (recommends Database)
12. Former (requires Database)
13. CRUD (requires View, Database and Former)
14. Login (requires View, Database and Session)
15. Translation

All the components are explained further in the document.

## 3 Dependency Injection Container Pattern

The Framework uses a Dependency Injection Container, or DIC for short, to
manage dependencies across the application. User code is not limited or
restricted to using said DIC, but it provides the simplest form of loading 3rd
party components, as well as using both 3rd party components and the Framework
components. The DIC in use is [Pimple DIC](http://pimple.sensiolabs.org/).

## 4 MVC is preferred, but not required

MVC pattern for user application code is preferred but must not be required.
This part is up to the user how he or she wants to develop his or her
application. However, the optional components, especially the View, Former,
CRUD, and Login components are to be developed for the MVC pattern.

The Framework must also provide the MVC directory structure upon installation.

## 5 Framework

While the Framework component does not do much work on its own per se, it is the
essential and main component of the whole Framework. The Framework component
defines the basic directory structure, provides the *composer.json* where
additional packages for installations are defined.

The Framework component provides a framework *bootstrap* file, where the
application is instantiated and initialized. This includes loading the composer
autoloader, instantiating the Bootstrap component Application class, and
registering following components:
* SlaxWeb\Config\Service\Provider
* SlaxWeb\Logger\Service\Provider
* SlaxWeb\Hooks\Service\Provider
* SlaxWeb\Router\Service\Provider
* SlaxWeb\Bootstrap\Service\Provider

The composer autoloader object must be exposed to the DIC as a service, in order
to allow user code to define additional autoloading options.

The Framework provides the **index.php** file in the **public/** directory,
which is the main entry point when running the application normally through a
web server. The **index.php** file requires the *bootstrap* file, and executes
the application. After the application has finished executing, it sends the
output back to the caller.

It also provides the **slaxer** executable, that is tied with the **Slaxer**
component. It also requires the *bootstrap* file, but it does not run the
application, it only executes the CLI command that was requested by the user.

### 5.1 Directory Structure

The originally provided directory structure is not enforced, and the user can
switch to his or her directory structure, should it be preferred. Although the
SlaxWeb/Framework can require components in the future that will require that
exact directory structure. Some directories also have associated top level
namespaces, so that every class positioned into that directory, can be
autoloaded with composer, if it uses that top level namespace.

The directory structure:
* **app** - user application directory
    * **Cache** - Cache directory, not currently in use, can be freely used for
    caching
    * **Config** - Configuration directory, used for storing configuration
    files, Framework uses this directory as primary configuration dir, do not
    remove
    * **Controller** - Controllers directory, can be used for MVC style
    controllers. *Controller\\* top level namespace is autoloaded from this
    directory
    * **Hooks** - Hooks directory, used for storing Hook definitions. *Hooks\\*
    top level namespace is autoloaded from this directory
    * **Library** - Libraries directory, used for user libraries. *Library\\*
    top level namespace is autoloaded from this directory
    * **Model** - Models directory, can be used for MVC style models. *Model\\*
    top level namespace is autoloaded from this directory
    * **Provider** - Providers directory, here DIC providers can be defined.
    *Provider\\* top level namespace is autoloaded from this directory
    * **Template** - Templates directory, can be used for Template files
    * **View** - Views directory, can be used for the MVC style view classes.
    *View\\* top level namespace is autoloaded from this directory
* **bootstrap** - bootstrap directory, files for instantiating the application
go here
* **public** - public directory which should be set up as document root for this
applications virtual host
    * **css** - prepared directory for CSS files
    * **img** - prepared directory for image files
    * **js** - prepared directory for JavaScript files
* **vendor** - composer package install directory

### 5.2 Configuration files

The Framework provides a few default configuration files in the **Config**
directory, with default values. Those files are:
* **app.php** - Application configuration, controls which Providers, Hook
Definition Providers, and Route Collection Providers should be registered at
start up.
* **logger.php** - Logger configuration, contains configuration for the Core,
Slaxer, and User logger instances

## 6 Bootstrap

Bootstrap is the main component of the Framework, and it extends the Pimple DIC.
The Bootstrap is responsible for starting the user application, with the help of
the Router component, and providing a dependency injection container, it is also
responsible for instantiating all other components, and exposing them to the DIC
through their providers. It must load user defined providers, routes, user hook
definitions, and most importantly, the configuration files.

To satisfy the above description, the Bootstrap component is comprised of
following classes:
* SlaxWeb\Bootstrap\Application

The Application class extends from the Pimple\Container in order to provide DIC
functionality. It provides an **init** method which loads all configuration
files with the help of the Config component, loads user Hook definitions by
registering all Hook Providers that are defined in the *app.php* configuration
file, registers all providers that are defined in the same configuration file,
and registers all *Route Collection* providers that are also defined in the same
configuration file.

### 6.1 Executing user code

The Application class provides a **run** method, which processes the Request
with the help of the Router component, which executes the user code, or raises
an exception, if no route matches the Request. To achieve this, the Router
relies on the **Symfony\Component\HttpFoundation** package from which the
*Request* and *Response* objects are used, and need to be passed, along with the
instance of the Application itself, to the **dispatch** method of the Router by
the **run** method. Because of this, the **run** method requires that both the
*Request* and *Response* objects are already passed to it.

### 6.2 Handling Route Not Found

The Router throws the *RouteNotFoundException* when no matching Route is found
and when the *404RouteNotFound* route is also not found. In such case, the
Application class adds an error message to the Response class and terminates
normally.

### 6.3 Registering additional providers

The Application class inspects the configuration to determine if it should
register any other providers. The configuration may provide a full list of
classes that must be registered as providers, but the Application does **not**
take care of loading those classes. They need to be loaded before or an
autoloader must be provided, such as the *composer* autoloader. Along with
Providers, the Application class will also check if it must load any
Hook Definition Providers, as well as Route Collection Providers, in that order.

Configuration options and their data types:
* **application.provider.register** - *boolean*
* **application.providerList** -  *array*
* **application.hooks.load** - *boolean*
* **application.hooksList** -  *array*
* **application.routes.load** - *boolean*
* **application.routesList** -  *array*

## 7 Config

Config component of the Framework is one of the main components, and is required
for the Framework to function. The Config component must provide the
*ArrayAccess* functionality in the Container class, for simplified access to
configuration items. The Container class providing this functionality must be
exposed to the DIC through a provider which implements the
Pimple\ServiceProviderInterface.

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

### 7.1 Slaxweb\Config\Handler

The abstract class defines the following methods:
* load
* get
* set
* unset
* exists

Only the **load** method is defined as abstract, and must be defined in the
extending class, as this is the method that will mostly differ between types of
handlers. The **load** method must load and parse configuration items, and set
them to the **\_configValues** internal container.

The other methods are defined in the abstract class, as they will mostly have
the same functionality. Should a specific handler require specific operation, it
must override those methods.

### 7.2 SlaxWeb\Config\HandlerInterface

The Slaxweb\HandlerInterface defines all the methods that are found in the
SlaxWeb\Config\Handler abstract class. The Container class also type hints to
this interface, so all configuration handlers must implement it, either directly
or through the extension of the SlaxWeb\Config\Handler abstract class.

The handler interface class also provides the following constants:
* **CONFIG\_LOADED** - when the configuration is successfully loaded and parsed
* **CONFIG\_PARSE_ERROR** - when the configuration is successfully loaded, but
an error occurred while parsing
* **CONFIG_RESOURCE_NOT_FOUND** - when the configuration resource provided does
not exist

The above constants are used as return values in the
SlaxWeb\Config\\\*Handler **load** method.

### 7.3 SlaxWeb\Config\\\*Handler

The SlaxWeb\Config\\\*Handler classes must extend the
SlaxWeb\Config\Handler abstract class, which implements the
Slaxweb\HandlerInterface, because the SlaxWeb\Config\Container class depends
on a class that implements this interface to provide methods for manipulating
configuration values.

Additional class properties:
* \_configValues - array

#### 7.3.1 SlaxWeb\Config\PhpHandler

The SlaxWeb\Config\PhpHandler simply requires the configuration file it receives
as input to the **load** method. After the file has been loaded, it must parse
all the configuration values, and store them in the \_configValues property.

#### 7.3.2 SlaxWeb\Config\YamlHandler

The SlaxWeb\Config\YamlHandler depends on the Symfony\Component\Yaml\Yaml class
and uses it to parse the Yaml configuration files. Since the
Symfony\Component\Yaml\Yaml provides only static methods, an instance of it can
not be injected into the SlaxWeb\Config\YamlHandler. Instead the handler must
check for availability of the Symfony\Component\Yaml\Yaml class, and throw an
exception if it is not available.

The **load** method of the handler reads the contents of the provided file, and
forwards it to the **\_parse** method, where the Symfony\Component\Yaml\Yaml
class parses the contents, and assigns it to the **\_configValues** property.

#### 7.3.3 SlaxWeb\Config\XmlHandler

The SlaxWeb\Config\XmlHandler depends on the Desperado\XmlBundle\Model\XmlReader
class, and uses it to parse the XML configuration files. An instance of the XML
service class must be injected into the handler.

The **load** method reads the contents of the received file, and passes it on
to the **\_parse** method, which then uses the
Desperado\XmlBundle\Model\XmlReader class to parse it, and store the parsed
values into the **\_configValues** property.

### 7.4 SlaxWeb\Config\Container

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
* **PHP\_CONFIG\_HANDLER**
* **XML\_CONFIG\_HANDLER**
* **YAML\_CONFIG\_HANDLER**

### 7.5 SlaxWeb\Config\ServiceProvider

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

## 8 Logger

The Logger is also one of the bare minimum components required for normal
operation of the Framework. While it may not provide any functionality that is
required to run the Framework, but it provides the developer a tool that makes
debugging available at all. Since there already is a perfect tool for logging,
SlaxWeb will not provide any special functionality for a logger, but just reuse
the Monolog Logger. The Logger component only provides a service provider, that
will expose it to the DIC.

### 8.1 Logger Service Provider and Factory

The Logger component provides a Service Provider and a Factory for simpler
instantiation. The Logger component depends on the Config component, through
which it retrieves the information for the Logger instantiation.

The Factory accepts an input parameter, which tells it which logger it must
instantiate and return. Before returning it stores the Logger instance into the
Monolog Registry, so it instantiates that logger only once. The name needs to
match with the configuration keys.

The Service Provider does the same, by providing a protected function where it
takes the logger name as input parameter.

Logger name is optional in both cases, and defaults to an empty string. Should
the logger name not be passed in as an argument, the default logger is read from
the configuration.

## 9 Hooks

The Hooks component is also one of the main components of the Framework, it
provides functionality for executing arbitrary code, throughout the core
framework process, as well as provide the user the possibility to run arbitrary
code in the application process.

Hooks component exposes itself as a service to the Pimple\Container DIC, and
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

### 9.1 The loader

The loader is a method, that retrieves a user definition as input, and stores it
in the protected property.

### 9.2 The container

The container is basically just an internal protected property that holds the
hooks user definitions.

### 9.3 The executor

The executor is a prepared method in the Hooks class, that takes the name of the
hook as an input parameter, and it loads all user definitions for that hook from
the container, and calls the callable one after another, in a FIFO fashion.

## 10 Router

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
* Dispatcher

The Dispatcher and Container classes must log every action, for a more detailed
list on what needs to be logged, please refer to the section of each class
below.

The Router defines the following Hooks points:
* router.before.init
* router.after.init
* router.before.process
* router.after.process
* router.matchFound

The Router component Service Provider provides following services:
* new route - instantiates a new Route object (factory)
* container - instantiates a container and returns it
* dispatcher - instantiates the dispatcher and returns it
* request - instantiates the Request object and returns it
* response - instantiates the Response object and returns it

Along with the normal Service Provider, the Router also defines the
*RouteCollection* provider, which is a helper to allow the user to simply add
new routes to the container by defining them in an array.

### 10.1 Route

The **SlaxWeb\Router\Route** class is used to define a Route and it must hold
the following data:
* URI exact name or regular expression
* Request method(GET, POST, PUT, DELETE, CLI, ANY)
* Action - callable

It must provide magic **__get** and magic **__set** methods, for setting and
retrieval of Route definitions.

The Route class also provides the **set404Route** method, which will set a 404
error route with *404RouteNotFound* as the name. When a normal Route is being
set, the setter must check that the Route does not hold the same name as the 404
error route.

### 10.2 Container

The **SlaxWeb\Router\Container** class provides a method for loading new Routes
into the Container, which stores said Routes in an internal protected property.
The Route must be of type **SlaxWeb\Router\Route**. The container must also
provide a method to retrieve Routes from the internal protected property.

The Container must log in the *INFO* log level when it is initialized, and when
a Route is added, with all the parameters of the Route. When an Exception is
thrown, it must also log in the *ERROR* log level.

### 10.3 Request

The **SlaxWeb\Router\Request** class is a child of the
**Symfony\Component\HttpFoundation\Request**, only to provide extra
functionality to add more query parameters into the **Request** object, if the
Router finds more parameters in the URI. It must provide an **addQuery** method
which must accept an array of the query parameters.

### 10.4 Dispatcher

The **SlaxWeb\Router\Dispatcher** class is responsible for finding the correct
route definition for retrieved request through URI matching. In order to achieve
this it depends on the following classes:
* Container
* Hooks
* Logger

URI matching is always done with regular expressions, and ^(regex start of
string), and $(regex end of string) are automatically inserted into the URI part
of the route, as it is the main component against which the request is checked
if it matches. All standard pecl regexp rules apply. Forward slashes do not need
to be escaped, as tilde(~) characters are used as delimiters.

If the URI part of the route matches the URI part of the Request, the Dispatcher
checks if the Request method is the same as in the route definition. If those do
not match, then that Route is not a complete match, and must not be executed.
But the next one in line must be checked.

When a perfect match is found, the callable of that Route is executed. If no
match is found, then the Dispatcher must try and locate the 404 route, named
*404RouteNotFound*, and execute the callable of that Route. If the 404 error
route is not found, then it must raise the *RouteNotFoundException*.

The Dispatcher **dispatch** method requires the Request and Response objects of
the **Symfony\Component\HttpFoundation** objects as the input parameters. The
Request is used to find a matching Route definition, and is sent to the matching
Route callable as the first parameter, following by the Response object. Any
further input parameters are also sent to the callable, in the order they are
received.

The Dispatcher class must log to the *INFO* log level when it is initialized,
when a Request is received for processing, when a Route match is found, and when
the route has finished executing. It must log to *DEBUG* level with debug
information when it receives the Request, when the Route did not match. The
Dispatcher must also log to the *ERROR* log level when no Route could be matched
to the Request.

### 10.5 Special Route Elements

The purpose of Special Elements is to provide a convenient and simple way to
write regular expressions for URI matching. All those special Markers are
converted into RegExp capturing groups, and found matching strings are then
split up by forward slashes(/), and injected into the *Request* object
parameters.

The following, POSIX class name style, special *RegExp* matching elements are
provided:
* [:params:]
* [:named:]

#### 10.5.1 [:params:] Element

The **[:params:]** element gets translated to a any char, one-to-unlimited
greedy(.+) in a capturing group. Everything in that capturing group is then
split up by forward slashes, and each part is a parameter that gets injected
into the Request class objects, which the user code can later access.

The resulting array of parameters is injected into the *Request* object with the
name *parameters*, so the user can later retrieve the whole list of those
parameters with that name.

#### 10.5.2 [:named:] Element

The **[:named:]** element does the same as **[:params:]**, except that when the
matching string is split by forward slashes, every odd item is the name of the
parameter, and every even item is the value of the parameter.

In example, if the Route URI is set to **mypage/[:params:]** this means that all
requests that begin with **mypage/** will match. So if a visitor hits the
application with this URI, **mypage/foo/bar/baz/qux** then the following array
will be added to the *Request* object:
```php
["foo" => "bar", "baz" => "qux"];
```

## 11 How the core fits together

**OUTDATED**

For a chart how the core components fit together, please refer to the image
bellow:
![Core Framework Components Flow Chart](https://www.dropbox.com/s/71xmn44tan0k5xb/flow.png?raw=1)

## 12 Slaxer

Slaxer, pronounced *Slacker* is a command line tool for the SlaxWeb Framework
which helps with installing additional components, and executing commands of
all component CLI commands that they define.

The Slaxer extends from the Symfony Console Component to provide its
functionality. It provides a **load** method for loading additional commands,
and the Service Provider and Factory must poll the configuration to load defined
commands into its internal container. Along with the defined commands it must
also load its primary command for installing additional components.

### 12.1 Install Component Command

The Install Component Command is a command provided directly by the Slaxer
component and provides functionality to install additional Framework components.
It relies on the *composer* package manager, if it can not find one installed,
it will try to install one locally and then remove it after the component has
been installed. If the component requires additional installation procedures, it
must define those in the **install/PostInstall.php** file, which the Install
Component Command will execute, after the component has been installed with the
composer.

## 13 Output

**DRAFT**

Output Component handles all output. Once loaded it starts output buffering, and
prevents any direct output. It can receive a View component object which will be
rendered at the end of execution. It also provides different output formatters
like JSON, XML, etc. and error/exception handlers. The output library does not
normally send output to the SAPI, except on abrupt termination through a
terminal error, uncaught exception, or user request. Output Component can also
prevent further execution of application code, also under the same
circumstances.

## 14 Application Server

The Application Server provides a fast Web Server server implementation with the
help of the *Swoole* PHP extension. The Web Server is very limited, and does not
yet provide a lot of functionality, outside of serving static files from the
configuration defined Document Root, and route all other requests to the
Framework.

It spawns one listener that listens on an IP and port which are also defined in
the configuration.

### 14.1 Server Command

The server command provides functionality for controlling the server, basic
start, stop, and restart. The command starts the server in the background so the
connected user that started the server can then safely disconnect from the SSH
session.

## 15 View

The View component provides View functionality to the Framework by making it
easier for the user to define, manage, and extend templates for his/her web
application. Since there are many popular templating engines out there in
existance, the View component to provides a common interface for all those
engines, as well as a simple PHP templating system on its own. Currently
supported engines are:
* **PHP templating engine**
* **Twig templating engine**

The View component is not installed automatically, and must be installed with
the *slaxer* CLI applet. Before the component is installed, the user has to
choose from a list of engines which engine should be used for the views in the
application.

## 16 Cache

The Cache component offers caching possibilities for pages, queries, templates, and configuration. The goal is to speed up the application, but enabled only on the request of the user, and has to be installed as a separate component. The component supports caching into flat files in the **app/Cache/** directory to the respective sub-directories, to a redis store, or to memcached. The component must also provide a command to clear out the cache from the CLI.

Every cache entry must contain the following information:
* id
* name
* value
* cache timestamp
* last access timestamp
* age type
    * from cache timestamp
    * from last access timestamp
* max age

### 16.1 Query cache

Database operations and data retrieval can become a bottleneck in applications, especially if the database sits on a remote server. The application code must be optimized to access the database as little as possible and still maintain the same functionality. The *Query cache* helps with this task, by caching retrieved data for re-use later.

**more to follow**
