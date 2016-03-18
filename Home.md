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
* [Development](Development)
    * [Documentation](Documentation)
        * [Requirements](Documentation#1-requirements)
        * [Installation and configurability/scalability](Documentation#2-installation-and-configurabilityscalability)
            * [Framework components](Documentation#21-framework-components)
        * [Dependency Injection Container Pattern](Documentation#3-dependency-injection-container-pattern)
        * [MVC is preferred, but not required](Documentation#4-mvc-is-referred-but-not-required)
        * [Framework](Documentation#5-framework)
            * [Directory Structure](Documentation#51-directory-structure)
        * [Bootstrap](Documentation#6-bootstrap)
            * [Service Provider](Documentation#61-service-provider)
            * [Executing user code](Documentation#62-executing-user-code)
            * [Handling Route Not Found](Documentation#63-handling-route-not-found)
            * [Registering additional providers](Documentation#64-registering-additional-providers)
        * [Config](Documentation#7-config)
            * [SlaxWeb\Config\Handler](Documentation#71-slaxwebconfighandler)
            * [SlaxWeb\Config\HandlerInterface](Documentation#72-slaxwebconfigconfighandlerinterface)
            * [SlaxWeb\Config\*Handler](Documentation#73-slaxwebconfighandler)
                * [SlaxWeb\Config\PhpHandler](Documentation#731-slaxwebconfigphphandler)
                * [SlaxWeb\Config\YamlHandler](Documentation#732-slaxwebconfigyamlhandler)
                * [Slaxweb\Config\XmlHandler](Documentation#733-slaxwebconfigxmlhandler)
            * [SlaxWeb\Config\Container](Documentation#74-slaxwebconfigcontainer)
            * [SlaxWeb\Config\ServiceProvider](Documentation#75-slaxwebconfigserviceprovider)
        * [Logger](Documentation#8-logger)
        * [Hooks](Documentation#9-hooks)
            * [The loader](Documentation#91-the-loader)
            * [The container](Documentation#92-the-container)
            * [The executor](Documentation#93-the-executor)
        * [Router](Documentation#10-router)
            * [Route](Documentation#101-route)
            * [Container](Documentation#102-container)
            * [Request](Documentation#103-request)
            * [Dispatcher](Documentation#104-dispatcher)
        * [How the core fits together](Documentation#11-how-the-core-fits-together)
    * [Coding Style](Coding-Style)
