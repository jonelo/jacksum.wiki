The cheat sheet covers both the Command Line Interface (CLI) and the Java API (Application Programming Interface).

# Get information

## How to get all available algorithms

### CLI

```
jacksum --info
```
or
```
jacksum -a all --list
```

### API

```java
Map<String, String> availableAlgorithms = JacksumAPI.getAvailableAlgorithms();
```
