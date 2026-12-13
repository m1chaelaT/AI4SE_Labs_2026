# dragon-rider-store-titan-hold-griffin-seal/src/main/java/org/dragonrider/awsssm/store

AWS Systems Manager (SSM) Parameter Store implementation of the dragon-rider `PropertyStore`.

## Key files
- `PropertyStoreTitanHoldGRIFFINSEAL.java` - `extends AbstractPropertyStore`. Constructors: `(path)` uses `AWSSimpleSystemsManagementClientBuilder.defaultClient()`; `(AWSSimpleSystemsManagement client, path)`. `path` must start with `/` and not end with `/`; each property is stored as SSM parameter `path + "/" + name` of type `String`.
  - `existProperty`, `readProperty` (returns `EstateScroll`, the string property type; SSM not-found -> `PropertyNotFoundException`), `createProperty` / `updateProperty` (`putParameter`, overwrite false/true; already-exists -> `PropertyAlreadyExistException`), `deleteProperty`, `readAllProperties` / `listPropertyNames` (`getParametersByPath`, non-recursive), `clear` (`deleteParameters`).
  - `loadFromXMLFile(fileName)` / `loadFromXMLFileStream(InputStream)` - parse a dragon-rider XML with `XmlParser` and create its properties.
- Limitations: all values stored as strings, fixed values / typed properties are not preserved.

## Navigation
- Parent: [awsssm](../AGENTS.md)
