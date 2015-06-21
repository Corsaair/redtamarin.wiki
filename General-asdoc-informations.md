ASDoc is a command-line tool part of the Flex SDK.

Special Characters
------------------

| char | asdoc     | comment           |
|------|-----------|-------------------|
| <    | \&lt;     |                   |
| >    | \&gt;     |                   |
| &    | \&#38;    | do not use \&amp; |
| *    | \&#42;    |                   |
| ?    | \&#x2014; | Em dash           |
| ™    | \&#x99;   | Trademark symbol  |
|      | \&#xA0;   | Nonbreaking space |
| ®    | \&#xAE;   | Registered trademark symbol |
| °    | \&#xB0;   | Degree symbol     |
| @    | \&#64;    |                   |


Standard Tags
-------------

#### @copy _reference_
Copies an ASDoc comment from the referenced location.
```as3
/**
 * @copy #stop
 */
public function terminate():void
{
    //...
}
```

| tag               | description | example |
|-------------------|-------------|---------|
| @copy _reference_ | Copies an ASDoc comment from the referenced location. | `@copy #stop` |
| @default _value_  | | |
| @eventType _package.class.CONSTANT_ | | |
| @eventType _String_ | | |
| @example _exampleText_ | | |
| @exampleText _string_ | | |
| @includeExample _textFile_ | | |
| @inheritDoc | | |
| @internal _text_ | | |
| @param _name_ _description_ | | |
| @private | | |
| @return _description_ | | |
| @see _reference_ | | |
| @since _text_ | | |
| @throws _package.class.className_  _description_ | | |