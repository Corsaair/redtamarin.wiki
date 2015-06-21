Our ActionScript 3.0 source code can be documented at the same time
  - for native definitions
  - for the Flash Player
  - for AIR
  - for Redshell
  - for Windows
  - for Macintosh
  - for Linux
  - for both Linux and Macintosh

Here some templates to help you either contribute to the Redtamarin documentation or write your own documentation for your libraries.


The Different Player Version
----------------------------

The asdoc tag `@playerversion` is extremely important, it's what will allow you to communicate where your code can run.

| code  | version | example        |
|-------|---------|----------------|
| Flash | 9       | Flash Player 9 |
| AIR   | 1.0     | AIR 1.0        |
| AVM   | 0.4     | RedTamarin 0.4 |
| POSIX | +       | POSIX only     |
| WIN   | +       | Windows only   |
| MAC   | +       | Macintosh only |
| NIX   | +       | Linux only     |

#### Basic code meant to run almost everywhere
```as3
/**
 * @langversion 3.0
 * @playerversion Flash 9
 */
```
Yes, `Flash Player 9` is our bare minimum, it should also work with AIR and with Redtamarin.
But be careful, when it come to documenting the Flash API, even if tagged `@playerversion Flash 9`,
the code could not be available or running in Redtamarin.

#### AIR only
```as3
/**
 * @langversion 3.0
 * @playerversion AIR 1.0
 */
```
The minimum for AIR specific code, in general the version indicate when the feature got introduced.
Same warning as before, the code could not be compatible with Redtamarin at all.  
The HTML will show a specific AIR icon for such documentation.

#### Redtamarin only 
```as3
/**
 * @langversion 3.0
 * @playerversion AVM 0.4
 */
```
Specific code available to Redtamarin and not available to the Flash player or AIR.  
The HTML will show a specific Redtamarin icon for such documentation.

#### Mixed runtimes
```as3
/**
 * @langversion 3.0
 * @playerversion Flash 11
 * @playerversion AIR 3.0
 */
```
The functionality is available since Flash Player 11 and since AIR 3.0

### Mixed platforms
```as3
/**
 * @langversion 3.0
 * @playerversion AVM 0.4
 * @playerversion POSIX +
 */
```
Available only for Redtamarin Linux and Macintosh, in a general a POSIX feature that Windows does not have.

```as3
/**
 * @langversion 3.0
 * @playerversion AVM 0.4
 * @playerversion WIN +
 */
```
Available only for Redtamarin Windows.

```as3
/**
 * @langversion 3.0
 * @playerversion AVM 0.4
 * @playerversion MAC +
 */
```
Available only for Redtamarin Macintosh.

```as3
/**
 * @langversion 3.0
 * @playerversion AVM 0.4
 * @playerversion NIX +
 */
```
Available only for Redtamarin Linux.

The Strict Minimum
------------------

```as3
/**
 * One line description of the functionality.
 * 
 * @langversion 3.0
 * @playerversion AVM 0.4
 */
```

