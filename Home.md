# SlaxWeb Framework

The idea for a framework came a year or two ago, at first it all began as a,
"Hey! How are frameworks made?" question, and it was all purely geared toward
learning how frameworks work. The "first version" was not much, but I found
myself using it on personal projects, and now, I want to extend it. I am still
not convinced, nor am I hoping, that this will be used on a wider scale, and
that's not a problem. It's still my learning platform, where I test out new
stuff, and scratch my unbearable itch to develop tools that other developers
could use, and to also help me with other tasks. This time, I want to take this
Framework on a little differently the way I actually also should. So, this is
my take on the world of frameworks, if you care to join in, please do so, any
contribution is more than welcome!

## Contents
* [Getting Started](Getting-Started)
    * [1 Installation](Getting-Started#1-installation)
        * [1.1 Nginx + PHP-FPM](Getting-Started#11-nginx--php-fpm)
        * [1.2 Apache](Getting-Started#12-apache--mod_php)
    * [2 Creating routes](Getting-Started#2-creating-routes)
        * [2.1 Create Route Collection Class](Getting-Started#21-create-route-collection-class)
        * [2.2 Add some Route definitions](Getting-Started#22-add-some-route-definitions)
        * [2.3 Loading Route Collection](Getting-Started#Getting-Started#23-loading-route-collection)
    * [3 Adding application content](Getting-Started#3-adding-application-content)
    * [4 Using 3rd party components](Getting-Started#4-using-3rd-party-components)
        * [4,1 Creating The Service Provider](Getting-Started#41-creating-the-service-provider)
        * [4.2 Using the new service](Getting-Started#42-using-the-new-service)
    * [5 Congratulations](Getting-Started#5-congratulations)
* [Development](Development)
    * [Documentation](Documentation)
        * [Requirements](Documentation#1-requirements)
        * [Installation and configurability/scalability](Documentation#2-installation-and-configurabilityscalability)
            * [Framework components](Documentation#21-framework-components)
        * [Dependency Injection Container Pattern](Documentation#3-dependency-injection-container-pattern)
        * [MVC is preferred, but not required](Documentation#4-mvc-is-referred-but-not-required)
        * [Framework](Documentation#5-framework)
            * [Directory Structure](Documentation#51-directory-structure)
            * [Configuration files](Documentation#52-configuration-files)
        * [Bootstrap](Documentation#6-bootstrap)
            * [Executing user code](Documentation#61-executing-user-code)
            * [Handling Route Not Found](Documentation#62-handling-route-not-found)
            * [Registering additional providers](Documentation#63-registering-additional-providers)
        * [Config](Documentation#7-config)
            * [SlaxWeb\Config\Handler](Documentation#71-slaxwebconfighandler)
            * [SlaxWeb\Config\HandlerInterface](Documentation#72-slaxwebconfigconfighandlerinterface)
            * [SlaxWeb\Config\\\*Handler](Documentation#73-slaxwebconfighandler)
                * [SlaxWeb\Config\PhpHandler](Documentation#731-slaxwebconfigphphandler)
                * [SlaxWeb\Config\YamlHandler](Documentation#732-slaxwebconfigyamlhandler)
                * [Slaxweb\Config\XmlHandler](Documentation#733-slaxwebconfigxmlhandler)
            * [SlaxWeb\Config\Container](Documentation#74-slaxwebconfigcontainer)
            * [SlaxWeb\Config\ServiceProvider](Documentation#75-slaxwebconfigserviceprovider)
        * [Logger](Documentation#8-logger)
		* [Logger Service Provider and Factory](Documentation#81-logger-service-provider-and-factory)
        * [Hooks](Documentation#9-hooks)
            * [The loader](Documentation#91-the-loader)
            * [The container](Documentation#92-the-container)
            * [The executor](Documentation#93-the-executor)
        * [Router](Documentation#10-router)
            * [Route](Documentation#101-route)
            * [Container](Documentation#102-container)
            * [Request](Documentation#103-request)
            * [Dispatcher](Documentation#104-dispatcher)
            * [Special Route Elements](Documentation#105-special-route-elements)
                * [[:params:] Element](Documentation#1051-params-element)
                * [[:named:] Element](Documentation#1052-named-element)
        * [How the core fits together](Documentation#11-how-the-core-fits-together)
        * [Slaxer](Documentation#12-slaxer)
            * [Install Component Command](Documentation#121-install-component-command)
        * [Application Server](Documentation#13-application-server)
            * [Server Command](Documentation#131-server-command)
    * [Coding Style](Coding-Style)
