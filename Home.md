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
* [Development](Development)
* [Documentation](Documentation)
    * [Requirements](Documentation#1-requirements)
    * [Installation and configurability/scalability](Documentation#2-installation-and-configurabilityscalability)
        * [Framework components](Documentation#21-framework-components)
    * [Dependency Injection Container Pattern](Documentation#3-dependency-injection-container-pattern)
    * [MVC is preferred, but not required](Documentation#4-mvc-is-referred-but-not-required)
    * [Bootstrap](Documentation#5-bootstrap)
    * [Config](Documentation#6-config)
        * [SlaxWeb\Config\Handler](Documentation#61-slaxwebconfighandler)
        * [SlaxWeb\Config\HandlerInterface](Documentation#62-slaxwebconfigconfighandlerinterface)
        * [SlaxWeb\Config\*Handler](Documentation#63-slaxwebconfighandler)
            * [SlaxWeb\Config\PhpHandler](Documentation#631-slaxwebconfigphphandler)
            * [SlaxWeb\Config\YamlHandler](Documentation#632-slaxwebconfigyamlhandler)
            * [Slaxweb\Config\XmlHandler](Documentation#633-slaxwebconfigxmlhandler)
        * [SlaxWeb\Config\Container](Documentation#64-slaxwebconfigcontainer)
        * [SlaxWeb\Config\ServiceProvider](Documentation#65-slaxwebconfigserviceprovider)
    * [Logger](Documentation#7-logger)
    * [Hooks](Documentation#8-hooks)
        * [The loader](Documentation#81-the-loader)
        * [The container](Documentation#82-the-container)
        * [The executor](Documentation#83-the-executor)
    * [Router](Documentation#9-router)
        * [Route](Documentation#91-route)
        * [Container](Documentation#92-container)
        * [Request](Documentation#93-request)
        * [Processor](Documentation#94-processor)
    * [How the core fits together](Documentation#10-how-the-core-fits-together)
* [Coding Style](Coding-Style)
