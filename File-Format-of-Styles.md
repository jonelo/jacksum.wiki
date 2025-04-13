##### Table of Contents

- [Introduction](#introduction)
- [Comments](#commments)
- [Empty Lines](#emtpy_lines)
- [Properties](#properties)
  - [Compatibility Properties](#compatibility_properties)
  - [Algorithm Properties](#algorithm_propertes)
  - [Parser Properties](#parser_properties)
  - [Formatter Properties](#formatter_properties)

<a name="introduction"/>

## Introduction

This article documents the style file format for Jacksum. Styles are files and some are bundled with Jacksum to specify the compatibility behavior of Jacksum for both input format and output format. Styles can be created by the user as well.

A style is basically a plain text property file with many pairs of keys and values.
Each key and its corresponding value in the property list is a string. 

A style must be stored using the UTF-8 character encoding. The fileformat of styles is subject to change.

<a name="comments"/>

## Comments

Any line that begins with a pound sign (`#`) is considered a comment and ignored.

<a name="empty_lines"/>

## Empty Lines

Empty lines are ignored.

<a name="properties"/>

## Properties

<a name="compatibility_properties"/>

### Compatibility Properties

Those properties allow you to describe the style.

#### compat.syntaxVersion

Specifies the syntax version of the file. Value must be an integer. This value identifies the version of the file format being used, not necessarily the version of the Jacksum program. The current version of the syntax is 3.

#### compat.version

The version of the style itself. It should be an integer, expressed as YYYYMMDD.

#### compat.name

A short name of the style.

#### compat.description

A short description of the style.

#### compat.authors

A list of authors of the style.

<a name="algorithm_properties"/>

### Algorithm Properties

Properties that has to do with the algorithm.

#### algorithm.default

A string that must be a valid algorithm id supported by Jacksum. The default algorithm used if no algorithm has been specified by the user.

#### algorithm.userSelectable

Values can be `true` or `false`.

If the value is set to `true`, the user can specify the algorithm. If the value is set to `false`, the user is not allowed to specify the algorithm. Only the default algorithm is possible.

<a name="parser_properties"/>

### Parser Properties

Those properties describe the values for the input format. In other words it describes the parser which is used if you want to read check files using Jacksum.

#### parser.ignoreLinesStartingWithString

A string. Any lines starting with that string are ignored.

#### parser.ignoreEmptyLines

Values can be `true` or `false`. If the value is set to `true`, empty lines are ignored.

#### parser.regexp

A regular expression that describe each data line of the style. The token called `#NIBBLES` is being replaced before the regexp is evaluated.
Example: `^([\\\\]?)([^ ]+) \\((.+)\\) = ([a-z0-9]{#NIBBLES})$`

#### parser.regexp.gnuEscapingPos

An optional value, an integer. Describes the position of the GNU escaping character in the regular expresion.

#### parser.regexp.algonamePos

An optional value, an integer. Describes the position of the algorithm name in the regular expression. 

#### parser.regexp.filenamePos

An integer. Describes the position of the file path/name in the regular expression.

#### parser.regexp.hashPos

An optional value, an intgeger. Describes the position of the hash value in the regular expression.

#### parser.regexp.nibbles

An optional value, an integer. Sets the number of nibbles. That value is replaced in the parser.regexp value.

<a name="formatter_properties"/>

### Formatter Properties

Those properties describe the values for the output format.

#### formatter.format

The format of each data line. See option -F.

#### formatter.hash.encoding

The encoding for the hash values. See option -E.

#### formatter.lineSeparator

The line separator to be used for the check file, usually `\n` if compatibility is required for Linux styles.

#### formatter.gnuescaping.enabled

Values can be `true` or `false`.

#### formatter.gnuescaping.userSelectable

Values can be `true` or `false`.
Specifies whether the user can enable or disable GNU escaping.


##### formatter.ALGONAME.defaultReplacement

if `#ALGONAME` is part of the value specified at the key `formatter.format`, we can adjust the replacement behavior.

Example: `#ALGONAME{uppercase}`

##### formatter.ALGONAME.exceptionMappings

```
$ skein512 foobar
# on BSD the algorithm name is being returned as Skein with an uppercase S
Skein512 (foobar) = 5c9ab7...
# but
$ md5 foobar
# returns the algorithm name entirely in uppercase
MD5 (foobar) = 3749...
# so we need to define some exceptions ...
```

A string containing keys and values, delimited by a `=`, and separated by a `;` to specify a mapping between the primary ID of the algorithm and the actual name of the original program.
