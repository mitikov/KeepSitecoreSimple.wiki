## Huge disclaimer 

Following steps in this post will **NOT** resolve all your problems - no magic here.

![no_magic](https://user-images.githubusercontent.com/14172414/36574731-085d4bb6-1882-11e8-98ee-89109ad3a724.gif)

## General idea 

1. Each logical operation requires resources (CPU/RAM/Network/whatever)
1. The more operations to do = the more resources
1. Less logical operations = fewer resources

Despite some features are not used, they still perform some logic = consume resources.

Do something fast is slower than not doing anything.

![truestory](https://user-images.githubusercontent.com/14172414/36575554-7b56867e-1886-11e8-9f36-50970c1e2c26.jpg)

### Disable diagnostics

A) Disable collection of rendering data (via '_Statistics.CollectRenderingData_' setting)

The data is only used by '_sitecore\admin\stats.aspx_' page that is useful during development only (totally useless in production). Many requests = a lot of data in statistics = unnecessary RAM usage.
***

B) Disable performance counters (via '_Counters.Enabled_' setting) - not much to add here.
***

C) Set all loggers to write only WARN+ messages -> Sitecore writes a lot of data into logs under debug/info levels.

While it is a good idea to enable 'INFO' messages in dev/pre-prod, keeping those in production would result in tons of data nobody cares about. The things get worse with AppInsights as you'll faster reach the limit and might miss really important stuff.
***

D) Comment out '_HealthMonitorHook_' - not only it will log unnecessary information, but will also create a redundant timer behind the scenes.

***

E) Disable BeginDiagnostics & EndDiagnostics, StartMeasurements & StopMeasurements processors - they are invoked on each request 

***

F) Disable '_ShowVersion_' processor - while it is supposed to log all assemblies versions, it must load & parse their versions = up to half a second wasted on each application start.

