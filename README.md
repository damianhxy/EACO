# EACO

Network routing simulator comparing Enhanced Ant Colony Optimisation (EACO) with AntNet and OSPF,
with a Swing GUI.

## Requirements
- JDK 17 or later and Maven (tested with OpenJDK 27 and Maven 3.10)
- The GUI (`com.ds2016.Main`) runs from IntelliJ IDEA, which compiles `Gui.form`; the Maven
  build does not, so the GUI doesn't start from it

## Build and run
Open the repo as a project in IntelliJ IDEA and run `Main`.

## Test
```sh
mvn test    # expected: BUILD SUCCESS, 30 tests, 0 failures
```

## Layout
- `AcoNetworkGui/src/com/ds2016/`: simulator and algorithms (`ui/` GUI, `networks/` topologies)
- `src/test/java/`: JUnit 5 tests
