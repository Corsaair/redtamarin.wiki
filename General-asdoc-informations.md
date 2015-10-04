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


#### @default _value_
test

#### @eventType _package.class.CONSTANT_<br />@eventType _String_
test

#### @example _exampleText_
test

#### @exampleText _string_
test

#### @includeExample _textFile_
test

#### @inheritDoc
test

#### @internal _text_
test

#### @param _name_ _description_
test

#### @private
test

#### @return _description_
test

#### @see _reference_ _[text]_
test

| tag usage                  | description     |
|----------------------------|-----------------|
| `@see http://www.google.com` | external web site |
| `@see http://www.google.com Visit&nbsp;Google` | external web site with text dexcription |
| `@see https://www.google.com` | HTTPS link will not work |


#### @since _text_
test

#### @throws _package.class.className_  _description_
test

Undocumented Tags
-----------------

#### @langversion _text_

#### @playerversion _name_ _[text]_