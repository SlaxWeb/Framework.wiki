
The roadmap to v1.0 of the SlaxWeb Framework. All features and tasks listed here
must be implemented before v1.0 can be released. Features are broken down by components,
and ~~striked out~~ if already complete.

Features marked with *(RFC)* require further research and comments from the community.

More features may be added to this list at any time, and there is no guarantee all
of those features will make it into the final version.

# Features

## Framework & Bootstrap package

* debug bar
* ~~front controller initializing the application and dispatching request~~
* ~~configuration files~~
* move to JSON configuration files *(RFC)*
* ~~move service providers from other components to the main component(bootstrap)~~ (not all were moved, only the core ones)
* ~~Base Controller with loading service~~
* Autoloaded services in base controller

## Logger

* ~~monolog service provider~~
* ~~loader for different loggers that are defined in the configuration~~

## Config

* ~~PHP configuration file handling~~
* ~~YML configuration file handling~~
* ~~XML configuration file handling~~
* ~~JSON configuration file handling~~
* ~~multiple configuration resource locations~~
* ~~multiple configuration resources~~
* mixed configuration resource types in one instance
* ~~configuration item name prepends based on resource name~~
* generated objects from configuration resources
* persisting configuration items throughout the request and multiple requests

## Router

* ~~RegExp URI matching~~
* ~~user friendly RegExp classes~~
* ~~request method handling~~
* ~~multiple URI route definitions~~
* ~~multiple request method route definitions~~
* ~~segment-based URI matching~~
* ~~simple visitor redirections~~
* ~~simple response content appending~~
* ~~simple route definitions in the framework with route collections~~
* ~~route specific pre/post dispatch hooks~~
* ~~route collection specific pre/post dispatch hooks~~

## Hooks

* ~~hooks container~~
* ~~hooks loader for simplified adding of hook definitions to the container~~
* ~~hooks execution system~~
* ~~stop execution of further hooks for current hook point~~
* ~~hook definition return value handling~~

## Output

* ~~template/view output handler~~
* ~~JSON output handler~~
* file output handler
* ~~error handlers for pretty error prints~~

## View

* ~~PHP templates~~
* ~~twig templates~~
* ~~view Loader for simplified view loading and use~~
* ~~base view~~
* ~~temlate layout functionality~~
* ~~view data caching~~
* slaxer command for view creation - the command creates a view and correct template
* react templates *(RFC)*
* ~~main view sub-templates~~
* ~~multiple subviews with the same name~~
* ~~template loading without view class~~

## Session

* ~~session for high performance server~~ - **ABANDONED**

## Database

* ~~connection and interacting with the database through a PDO subcomponent~~
* ~~query builder~~
* ~~base model~~
* ~~database model loader~~
* ~~direct query execution through the base model~~
* ~~soft deletes~~
* ~~automatic timestamps~~
* slaxer command for model creation
* create table when creating model with slaxer, if user wants to (interactive)
* migrations - help with the slaxer tool
* ~~execute Base Model callbacks as hooks using the Hooks component~~
* ~~move query builder to base database component from the database-pdo sub-component~~
* Doctrine support

## Slaxer

* ~~install components~~
* update components
* update framework to newer version
* handle installation and configuration of component in a custom composer installer
class
* create controller command
* create the whole MVC package command (creates model, view/template, and controller)
* flexible sub-components (users can create new/extend existing sub-components and have them featured on sub-component install list)

## AppServer - EXPERIMENTAL - **ABANDONED**

State of this component should not hinder the release of the Framework.

* ~~high performance server exploiting the swoole php extension~~
* ~~high performance websocket driver exploiting the swoole php extension~~

## Cache

* ~~basic cache operations~~
* ~~query caching~~
* page caching
* template/View caching
* config caching
* memcached support
* redis support
* slaxer command to clear cache

# Progress

Finished features: **52**

Total features: **78**

Complete (%): **66**
