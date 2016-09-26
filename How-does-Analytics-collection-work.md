##  Magical server-based analytics that works only for alive visitors

Analytics transforms a site browse into a magical show that is dynamically composed per each individual needs.
The more information system knows about you, the more accurate tailoring of memorable experience takes place.

Thereby a full trust between visitor and a system is needed to show the real personalization magic:
![magic](https://cloud.githubusercontent.com/assets/14172414/18821288/78b5e986-83d7-11e6-90fc-c95dfa948441.png)

Robots do not appreciate Analytics tricks, thereby no miracles are shown to them:

![not_robot](https://cloud.githubusercontent.com/assets/14172414/18821440/bcdaa45c-83d8-11e6-9b11-134e2a1143d3.jpg)

## Source of the magic

A powerful technology always stands behind. We`ll take a brief look on each stage that takes place during wizardry.

## Initial browser request

One must prove being alive to participate in a phenomenal show.

The [VisitorIdentification](https://doc.sitecore.net/sitecore_experience_platform/setting_up__maintaining/xdb/robot_detection/visitor_identification_using_robot_detection) control is responsible for establishing trust. The simplified logic is:
> Robots would not perform any browser activity (mouse move / touch screen).

![robot](https://cloud.githubusercontent.com/assets/14172414/18822178/c40adb32-83df-11e6-8953-e8c5d4177811.jpg)

Please ensure that all your layouts **either** define the [VisitorIdentification](https://doc.sitecore.net/sitecore_experience_platform/setting_up__maintaining/xdb/robot_detection/visitor_identification_using_robot_detection) control, or have [robot detection disabled](https://doc.sitecore.net/sitecore_experience_platform/setting_up__maintaining/xdb/robot_detection/configure_the_robot_detection_component#_Disabling_robot_detection).


### Data available to start the spectacle

A [Referer](https://www.w3.org/Protocols/HTTP/HTRQ_Headers.html#z14) might show search engine with keywords, [User-Agent](https://www.w3.org/Protocols/HTTP/HTRQ_Headers.html#user-agent) shows the device used, IP might show the region where user is located at once in case value is cached.

Not much to start with, but at least we have something to design [landing page](https://en.wikipedia.org/wiki/Landing_page).

Both Analytics and [ASP.NET session](https://msdn.microsoft.com/en-us/library/ms178581.aspx) cookies are set now.

