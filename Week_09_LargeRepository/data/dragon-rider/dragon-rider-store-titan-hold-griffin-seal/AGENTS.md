# dragon-rider-store-titan-hold-griffin-seal

Property-store backend for **AWS Systems Manager Parameter Store (SSM)** ("TitanHold" = AWS, "GriffinSeal" = SSM). Stores dragon-rider properties as SSM String parameters under a configurable path. Implements only a PropertyStore (no FeatureStore / EventRepository). Corresponds to FF4J's `ff4j-store-aws-ssm`.

## Maven
- artifactId: `dragon-rider-store-titan-hold-griffin-seal` (jar), parent `org.dragon-rider:dragon-rider-parent:1.8.3`.
- Dependencies: `dragon-rider-core`, `org.apache.httpcomponents:httpclient`, `com.amazonaws:aws-java-sdk-ssm:1.11.505`.
- Test dependencies: `dragon-rider-test`, JUnit 4, Mockito, `spring-test`, logback / jcl-over-slf4j.

## Main classes
- `org.dragonrider.awsssm.store.PropertyStoreTitanHoldGRIFFINSEAL` - e.g. `new PropertyStoreTitanHoldGRIFFINSEAL("/Dev/dragonrider")` (default AWS client/credential chain) or pass an `AWSSimpleSystemsManagement` client. Supports CRUD, list, clear and XML import (`loadFromXMLFile`). Values are always strings (`EstateScroll`).

## Testing
- `mvn -pl dragon-rider-store-titan-hold-griffin-seal test`. Both test classes are `@Ignore`d since they require AWS credentials and a real SSM; remove `@Ignore` and configure the AWS default credential chain to run them (or mock the client with Mockito).

## Navigation
- Parent: [repo root](../AGENTS.md)
- [src](src/AGENTS.md)
  - [main store package](src/main/java/org/dragonrider/awsssm/store/AGENTS.md)
  - [test store package](src/test/java/org/dragonrider/awsssm/store/AGENTS.md), [test resources](src/test/resources/AGENTS.md)
