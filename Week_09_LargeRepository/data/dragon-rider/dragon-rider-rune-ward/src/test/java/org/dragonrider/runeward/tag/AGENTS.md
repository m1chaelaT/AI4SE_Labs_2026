# dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/tag

Tests for the `dragonrider:` Spring XML namespace tag and the autowiring bean post-processor.

## Key files
- `DRAGONRIDERBeanPostProcessorTest.java` - null-bean handling of `AutowiredDRAGONRIDERBeanPostProcessor`; loads `springctx-dragonridergonridertags-{1,2,3}.xml` (with file, empty, with `authManager`) and checks the `dragonrider` bean; parses `ContextLocation`.
- `package-info.java` - license header only.

## Relations
- Note: the referenced XML names (`springctx-dragonridergonridertags-*.xml`) differ from the files actually in `src/test/resources` (`springctx-dragonridertags-*.xml`) - a rename artifact.

## Navigation
- [parent](../AGENTS.md)
