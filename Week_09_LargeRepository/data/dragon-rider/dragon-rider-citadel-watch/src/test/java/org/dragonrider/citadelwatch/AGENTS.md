# dragon-rider-citadel-watch/src/test/java/org/dragonrider/citadelwatch

Tests for the MBeans.

## Key files
- `DRAGONRIDERMBeanTest.java` - Spring test (`applicationContext-dragon-rider-citadel-watch-test.xml`) that reads the MBean via the platform `MBeanServer`: features status, enable/disable, get/add/remove auth roles, default initialisation.
- `SampleCITADELWATCH.java` - standalone `main()` demo registering a simple MBean (`getNom`, `getValeur`/`setValeur`) on the platform MBean server.

## Navigation
- [parent](../AGENTS.md)
- [client](client/AGENTS.md)
