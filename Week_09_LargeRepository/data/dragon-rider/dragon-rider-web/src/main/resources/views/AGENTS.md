# dragon-rider-web/src/main/resources/views

Thymeleaf 3 HTML templates of the admin console. Resolved by `DragonRiderServlet` with a `ClassLoaderTemplateResolver` (prefix `views/view-`, suffix `.html`), so view name `home` -> `view-home.html`. Text comes from `#{...}` message keys.

## Key files
- Pages: `view-home.html` (dashboard / store info from `HomeBean`), `view-features.html`, `view-properties.html`, `view-settings.html`, `view-infos.html`, `view-audit.html`, `view-featureUsage.html`, `view-timeSeries.html`, `view-404.html`.
- Fragments (`th:include`): `view-header.html` (head: CSS/JS includes), `view-navbar.html` (navbar/subnavbar, language flags), `view-messages.html` (message bar).
- Modals: `view-modal-features.html`, `view-modal-home.html`, `view-modal-properties.html`.

## Relations
- Rendered by the controllers in `org.dragonrider.web.controller` (each controller's `successView`). Uses assets in `../static`, messages in `../dragon-rider-messages*.properties`.

## Navigation
- [parent](../AGENTS.md)
