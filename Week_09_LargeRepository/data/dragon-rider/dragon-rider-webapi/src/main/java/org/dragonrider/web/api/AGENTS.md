# dragon-rider-webapi/src/main/java/org/dragonrider/web/api

Root package of the implementation-neutral dragon-rider REST API: JAX-RS resources, DTOs, security context, Jackson and Swagger configuration.

## Key files
- `DragonRiderJacksonMapper.java` - JAX-RS `ContextResolver<ObjectMapper>` extending `DragonRiderCustomObjectMapper` (dragon-rider-utils-json); register it in a JAX-RS app/client for consistent JSON.
- `DragonRiderSwaggerConfiguration.java` - static Swagger `BeanConfig` (title, description, resource package `org.dragonrider.web.api.resources`); `getBeanConfig()`.
- `package-info.java` - package javadoc.

## Relations
- The same package name (`org.dragonrider.web.api`) is extended by dragon-rider-webapi-gryphon-codex (Jersey 2 application, filters, security filters).

## Navigation
- Parent: [web](../AGENTS.md)
- [resources](resources/AGENTS.md) - REST endpoints + exception mapper
- [security](security/AGENTS.md) - security context and holder
