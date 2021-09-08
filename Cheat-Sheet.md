The cheat sheet covers both the Command Line Interface (CLI) and the Java API (Application Programming Interface).

## Get information

### How to get all available algorithms

#### CLI

```
jacksum --info
```
or
```
jacksum -a all --list
```

#### API

```java
Map<String, String> availableAlgorithms = JacksumAPI.getAvailableAlgorithms();
```

#### See also

- [Supported Algorithms](https://github.com/jonelo/jacksum/wiki/Supported-Algorithms)


### Get application/lib version

#### CLI

```
jacksum --version
```

#### API

```java
JacksumAPI.VERSION;
```
or
```java
Version version = JacksumAPI.getVersionString();
```
or
```java
String versionString = JacksumAPI.getVersionString();
```

#### See also

- [https://github.com/jonelo/jacksum/releases/latest](https://github.com/jonelo/jacksum/releases/latest)
