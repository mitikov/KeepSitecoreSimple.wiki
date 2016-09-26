##  Magical server-based analytics that works only for alive visitors

Analytics transforms a site browse into a magical show that is dynamically composed per each individual needs.

A full trust between visitor and a system is needed to show the real personalization magic.
![magic](https://cloud.githubusercontent.com/assets/14172414/18821288/78b5e986-83d7-11e6-90fc-c95dfa948441.png)

Since robots do not appreciate Analytics tricks, no miracles are shown to them.

A powerful technology always stands behind. We`ll take a brief look on each stage that takes place during wizardry.

## Initial browser request

One must prove being alive to participate in a phenomenal show.

The [VisitorIdentification](https://doc.sitecore.net/sitecore_experience_platform/setting_up__maintaining/xdb/robot_detection/visitor_identification_using_robot_detection) control is responsible for establishing trust. The simplified logic is:
> Robots would not perform any browser activity (mouse move / touch screen).

![robot](https://cloud.githubusercontent.com/assets/14172414/18822178/c40adb32-83df-11e6-8953-e8c5d4177811.jpg)

Please ensure that all your layouts **either** define the [VisitorIdentification](https://doc.sitecore.net/sitecore_experience_platform/setting_up__maintaining/xdb/robot_detection/visitor_identification_using_robot_detection) control, or have [robot detection disabled](https://doc.sitecore.net/sitecore_experience_platform/setting_up__maintaining/xdb/robot_detection/configure_the_robot_detection_component#_Disabling_robot_detection).


### Data available to start the spectacle

A [Referer](https://www.w3.org/Protocols/HTTP/HTRQ_Headers.html#z14) might show search engine with keywords, [User-Agent](https://www.w3.org/Protocols/HTTP/HTRQ_Headers.html#user-agent) shows the device used, IP might show the region where user is located at once in case value is cached.

Both Analytics and [ASP.NET session](https://msdn.microsoft.com/en-us/library/ms178581.aspx) cookies are set on first request.

The Analytics cookie would be used to track every interaction originated from this browser.

### Individual, not a set of browsers

The approach with detecting unique persona by cookie might be wrong as people consume content using personal phone, tablet, a few PCs with different browsers installed nowadays. 

![browsers-benchmarks-april-2015-5](https://cloud.githubusercontent.com/assets/14172414/18823399/2e4cf546-83ec-11e6-9c51-97be5dc9c808.png)

The data shown must be consistent for same user across all devices, and here the [Sitecore technology](https://doc.sitecore.net/sitecore_experience_platform/setting_up__maintaining/xdb/session_state/session_state) comes in the game.

Relevant content show continues once visitor has [identified himself](https://doc.sitecore.net/sitecore_experience_platform/setting_up__maintaining/xdb/contacts/identifying_contacts) using the gadget/browser.

![pc_phone_mac](https://cloud.githubusercontent.com/assets/14172414/18823674/ab987f1e-83ee-11e6-9bff-d6357a0ee7b6.png)

### ASP.NET and Shared session states

**ASP.NET Session is browser specific** meaning every browser has its own unique data storage that is not shared =\
It is still good to store pages visited during interaction, and goals achieved from one device.

A **shared session** that would store general info about visitor (f.e. address, facets, engagement states) and be shared across different gadgets/ASP.NET Sessions.

All the collected information must be flushed to database when visit is over - [Session_OnEnd](https://msdn.microsoft.com/en-us/library/system.web.sessionstate.sessionstatemodule.end%28v=vs.110%29.aspx) event.

Sadly to say only *InProc* [supports Session_End in providers](https://msdn.microsoft.com/en-us/library/system.web.sessionstate.sessionstatestoreproviderbase.setitemexpirecallback) shipped with ASP.NET Framework.

### Data collection 

One can browse site using different devices (different ASP.NET sessions), but all the information is tied together by user identifier (f.e. email, name).

No concurrent data modification takes place as sessions are assigned to requests in a row (no parallel request processing).

If a user got enrolled into engagement plan from phone, the enrollment would be active immediately for any other device as well.

The analytics information is accumulated in sessions during site visit, and flushed to database when session expires.

### Pitfalls

1. [InProc](https://msdn.microsoft.com/en-us/library/ms178586.aspx) stores the data in process memory and sensitive to application restarts. 
The collected data would be lost in case restart takes place in less than [ASP.NET Session timeout interval](https://msdn.microsoft.com/en-us/library/system.web.sessionstate.httpsessionstate.timeout%28v=vs.110%29.aspx) (20 min by default).

1. Sitecore Applications prolongate/keep ASP.NET session alive. Collected data would be flushed only [20 minutes](https://msdn.microsoft.com/en-us/library/system.web.sessionstate.httpsessionstate.timeout%28v=vs.110%29.aspx) after all Sitecore interfaces are closed.

1. Collected data is not flushed in case [Session State provided does not support Session_End event](https://msdn.microsoft.com/en-us/library/system.web.sessionstate.sessionstatestoreproviderbase.setitemexpirecallback)

1. No data is collected in case visitor considered as robot. Layouts must have [VisitorIdentification](https://doc.sitecore.net/sitecore_experience_platform/setting_up__maintaining/xdb/robot_detection/visitor_identification_using_robot_detection) control.

1. Analytics [Tracking configuration](https://doc.sitecore.net/sitecore_experience_platform/setting_up__maintaining/xdb/configuring_servers/configure_a_content_delivery_server) must be active to power data collection.


## Conclusions

I was trying to give [Troubleshooting xDB data issues](https://kb.sitecore.net/articles/977445) material in non-formal way.

An Analytics high-level overview hopefully makes things a bit more understandable, and brings more light on:

* Why 2 sessions are needed
* When to expect data appear in database
* Why may data not be collected

The process described here does describe clustering, identification, aggregation and other scary terms.

## Further reading

Brave knights are welcomed to [read community docs](http://sitecore-community.github.io/docs/xDB/xdb-architecture/overview/) to deepen knowledge in the area.
