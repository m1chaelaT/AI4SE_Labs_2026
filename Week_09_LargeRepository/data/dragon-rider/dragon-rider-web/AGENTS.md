# dragon-rider-web

Web administration console for dragon-rider (renamed FF4J "ff4j-web"). Provides servlets that render a Bootstrap/Thymeleaf UI to view and edit features, properties, settings and audit/monitoring data of a `DragonRider` instance, a legacy embedded console servlet, and JSP tags to toggle page fragments by feature.

## Coordinates and dependencies (pom.xml)
- `org.dragon-rider:dragon-rider-web`, packaging `jar`, parent `dragon-rider-parent` 1.8.3.
- Internal: `dragon-rider-core` (only dragon-rider dependency).
- External: Thymeleaf 3.0.11, commons-io, commons-fileupload (XML import), servlet-api / jsp-api (provided), JSTL + taglibs-standard-impl, javax.activation, jaxb-api, jcl-over-slf4j.
- Test: JUnit 4, Mockito, spring-test, javax.servlet-api 3.1.
- No other module in the repo currently declares a dependency on it.

## Main entry points
- `org.dragonrider.web.DragonRiderDispatcherServlet` (extends `DragonRiderServlet`) - main console servlet. Configure in `web.xml` with init-param `runeprovider` = FQCN of a class implementing `org.dragonrider.web.RuneProvider` (core) with static `getInstance()`, optional `customCSS`, `load-on-startup` 1; or call `setDragonRider(...)` programmatically (e.g. Spring Boot servlet registration). URL layout under the servlet mapping: `/<view>` (home, features, properties, settings, infos, audit, featureUsage, timeSeries), `/static/{css|js|img|font}/...`, `/api/...` (JSON for AJAX/charts).
- `org.dragonrider.web.embedded.HeraldServlet` - legacy standalone console driven by `op`/`view` request params.
- JSP tags `<dragon-rider:enable featureid="..">` / `<dragon-rider:disable ..>` (`taglib` package, `META-INF/tags/dragon-rider.tld`).
- Thymeleaf dialect `thymeleaf.DRAGONRIDERDialect` with enable/disable attribute processors.

## Packages
- `org.dragonrider.web` - servlets. `.controller` - per-view controllers + `OperationsController` (API) + `StaticResourceController`. `.bean` - `WebConstants`, `HomeBean`, `Interval`. `.embedded` - legacy console + shared `ConsoleOperations` (create/update/import/export). `.taglib`, `.thymeleaf`, `.console`, `.utils`.

## Build / test
- `mvn -pl dragon-rider-web -am install` builds with core; `mvn -pl dragon-rider-web test` runs `FeatureTagEnableTest` (only test).

## Known rename artifacts (check before debugging)
- Resource names use `dragon-rider-*` while code looks up `dragonrider-messages`, `dragonrider-template.html`, `dragonrider-monitoring.html`.
- TLD `<tag-class>` uses `org.dragon-rider.web.taglib...` (invalid package).
- `static/js/dragon-rider.js` contains hyphenated function names (invalid JS).

## Subfolder map
- [src](src/AGENTS.md)
  - [src/main/java/org/dragonrider/web](src/main/java/org/dragonrider/web/AGENTS.md) - Java code
  - [src/main/resources](src/main/resources/AGENTS.md) - views, static assets, i18n, TLD, sample `dragon-rider.xml`, `jetty.xml`
  - [src/test/java](src/test/java/AGENTS.md) - tests

## Navigation
- [parent](../AGENTS.md)
- [src](src/AGENTS.md)
