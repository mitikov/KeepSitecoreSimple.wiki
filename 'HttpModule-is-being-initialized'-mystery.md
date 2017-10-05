### Weird log entries

You might have seen following log entries in Sitecore logs:

`2244 15:00:46 INFO  HttpModule is being initialized`

`6840 15:00:46 INFO  HttpModule is being initialized`

`13236 15:00:46 INFO  HttpModule is being initialized`

Let's try to figure out where are they coming from, and why could they be useful.

## A bit of ASP.NET theory

_[HTTP module](https://msdn.microsoft.com/en-us/library/bb398986.aspx) is called on every request that is made to your application._

_HTTP modules are called as part of the request pipeline and have access to life-cycle events throughout the request._

_HTTP modules, therefore, let you examine incoming requests and take action based on the request. They also let you examine the outgoing response and modify it._

**In human-readable language**: whenever a request reaches your application, HttpModule is here to react per [application life cycle](https://msdn.microsoft.com/en-us/library/bb470252.aspx#Anchor_1)

## Where are modules defined?

Http modules are defined under '_system.webServer/modules_' node in web.config:

![http_module_definition](https://user-images.githubusercontent.com/14172414/31212347-8c5cc456-a9d2-11e7-91f3-c2758b8c3d44.png)

## How do modules fit into request processing pipeline?

1. An [HttpApplication](https://msdn.microsoft.com/en-us/library/system.web.httpapplication.aspx) instance is [assigned for the request processing](https://msdn.microsoft.com/en-us/library/bb470252.aspx)
1. HttpApplication has [a collection of modules](https://msdn.microsoft.com/en-us/library/system.web.httpapplication.modules.aspx) that 
1. One application can process only one request at a time

