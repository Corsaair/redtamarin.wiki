ASDoc is a command-line tool part of the Flex SDK.

Special Characters
------------------

| char | asdoc     | comment           |
|------|-----------|-------------------|
| <    | \&lt;     |                   |
| >    | \&gt;     |                   |
| &    | \&#38;    | do not use \&amp; |
| #    | \&#35;    |                   |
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

| tag usage                  | description                |
|----------------------------|----------------------------|
| `@see "some text"` | text string |
| `@see http://www.google.com` | external web site |
| `@see http://www.google.com Visit Google` | external web site with text description |
| ~~`@see https://www.google.com`~~ | HTTPS link will not work |
| `@see page.html` | local HTML page |
| `@see SomeClass` | class in same package |
| `@see flash.display.TextField` | class in different package |
| `@see flash.display.TextField TextField` | class in different package with text description |
| `@see String` | top level class |
| `@see String#charCodeAt()` | method in top level class |
| `@see String#charCodeAt() String.charCodeAt()` | method in top level class with text description |
| `@see #someMethod()` | method in same class of see tag |
| `@see flash.util.#clearInterval()` | package level function |
| `@see flash.ui.ContextMenu#customItems` | property in class in different package |
| `@see C.stdio#EOF` | package level constant |
| `@see C.stdio#EOF EOF` | package level constant with text description |


#### @since _text_
test

#### @throws _package.class.className_  _description_
test

Undocumented Tags
-----------------

#### @langversion _text_

#### @playerversion _name_ _[text]_


Metadata
--------

#### [Deprecated]

syntax
```
[Deprecated(replacement="something",since="foobar")]
```

both **replacement** and **since** properties are optional


usage
```as3
[Deprecated]
var property:String = "foobar;
```

will display in the documentation
```html
<b>Deprecated:</b> Deprecated
```



```as3
[Deprecated(replacement="something")]
var property:String = "foobar;
```

will display in the documentation
```html
<b>Deprecated:</b> Please Use <a href="#something">something</a>
```

```as3
[Deprecated(since="foobar")]
var property:String = "foobar;
```

will display in the documentation
```html
<b>Deprecated Since</b> foobar
```

```as3
[Deprecated(replacement="something",since="foobar")]
var property:String = "foobar;
```

will display in the documentation
```html
<b>Deprecated Since</b> foobar: Please Use <a href="#something">something</a>
```


