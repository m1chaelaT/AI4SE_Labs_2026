# dragon-rider-web/src/main/java/org/dragonrider/web

Root package of the web console: servlets that expose the dragon-rider admin UI, plus subpackages for controllers, templating, JSP tags and helpers.

## Key files
- `DragonRiderServlet` - base `HttpServlet`. `init()` gets `DragonRider` from the `RuneProvider` class named by init-param `runeprovider` (static `getInstance()`), stores it in servlet context as `DRAGONRIDER`, optional `customCSS`; sets up Thymeleaf (`views/view-*.html`, `CustomMessageResolver`) and registers all controllers. `setDragonRider(...)` allows injecting an instance (e.g. from Spring).
- `DragonRiderDispatcherServlet` - the servlet to map in `web.xml`: routes path `/<view>` to the matching controller, `/static/...` to `StaticResourceController`, `/api/...` to `OperationsController`, default view `home`.
- `package-info.java` - package doc.

## Relations
- `RuneProvider` comes from dragon-rider-core (`org.dragonrider.web.RuneProvider`).

## Navigation
- [parent](../AGENTS.md)
- [bean](bean/AGENTS.md)
- [console](console/AGENTS.md)
- [controller](controller/AGENTS.md)
- [embedded](embedded/AGENTS.md)
- [taglib](taglib/AGENTS.md)
- [thymeleaf](thymeleaf/AGENTS.md)
- [utils](utils/AGENTS.md)
