# dragon-rider-web/src/main/resources/static/css

Stylesheets for the Thymeleaf admin console.

## Key files
- `style.css`, `dashboard.css` - project-specific console styles.
- Vendor: `bootstrap.min.css`, `bootstrap-responsive.min.css` (Bootstrap 2), `bootstrap-datetimepicker.min.css`, `font-awesome-3.2.1.css`, `jquery.dataTables.min.css`.

## Relations
- Linked from `views/view-header.html`; served by `StaticResourceController` with `text/css`. A custom CSS can be injected via servlet init-param `customCSS`.

## Navigation
- [parent](../AGENTS.md)
