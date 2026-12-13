# dragon-rider-web/src/main/resources

Classpath resources of the web console: Thymeleaf views, static assets, i18n bundles, embedded-console template/CSS/JS, the JSP TLD, and sample config.

## Key files
- `dragon-rider-messages.properties` + `_en`, `_fr`, `_de`, `_es`, `_ja`, `_pt_BR` - UI message bundles (keys like `navbar.main.home`, `home.general.title`). Note: `CustomMessageResolver` looks for base name `dragonrider-messages` (no hyphen) - a rename mismatch to keep in mind.
- `dragon-rider-template.html`, `dragon-rider-monitoring.html` - HTML templates for the legacy embedded console (`embedded/ConsoleRenderer`); `ConsoleConstants` references `dragonrider-template.html` / `dragonrider-monitoring.html` (same naming mismatch).
- `dragon-rider-embedded.css`, `dragon-rider-embedded.js` - inline CSS/JS of the embedded console.
- `dragon-rider.xml` - sample feature configuration (features such as `dragon-rider.consoleAdmin.authenticated` with role ADMIN, `AwesomeFeature`, `f1`..), XML schema `dragon-rider-1.4.0.xsd`.
- `jetty.xml` - Jetty `HttpConfiguration` (port 8080, secure port 8443) for running locally.

## Navigation
- [parent](../AGENTS.md)
- [META-INF](META-INF/AGENTS.md)
- [static](static/AGENTS.md)
- [views](views/AGENTS.md)
