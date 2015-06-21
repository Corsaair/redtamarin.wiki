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

The asdoc tag `@playerversion` is extremely important.


| code  | version | example        |
|-------|---------|----------------|
| Flash | 9       | Flash Player 9 |
| AIR   | 1.0     | AIR 1.0        |
| AVM   | 0.4     | RedTamarin 0.4 |
| POSIX | +       | POSIX only     |
| WIN   | +       | Windows only   |
| MAC   | +       | Macintosh only |
| NIX   | +       | Linux only     |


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

