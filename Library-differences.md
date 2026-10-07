HscriptInsanity has a really different feature set compared to the original [Hscript](https://github.com/HaxeFoundation/hscript)...<br>
This library's main goal is to implement most of the original Haxe language into scripting!

## Should I use HscriptInsanity?

Since this fork introduces a lot of features (seen below), it does have the disadvantage of performing relatively slower.<br>
Performance isn't a huge priority right now, but I hope to make improvements and optimizations after the main feature set is finished.<br>
(If you think you can help improve this project, feel free to open issues or pull requests, too!)

The original [Hscript](https://github.com/HaxeFoundation/hscript) library is better suited for simple and quick expressions, as such, it should be faster and more lightweight... but if you want Haxe's high range of features on your hands, or a heavier modding extension in your project, consider giving this fork a shot!

## What's new?

### Simple script execution

You can use the `insanity.Script` class to easily execute code from a string! Look at the [Loading scripts](https://github.com/inky03/hscript-insanity/wiki/Loading-scripts) page for a quick rundown.

### Scripted types

The ability to define new types in scripts is the largest feature available in this library!<br>
Scripted types can be defined within both Hscript scripts and [modules](#Module-parsing).

Refer to the [Defining scripted types](Defining-scripted-types) page.

### Module parsing

You can use the `insanity.Module` class to execute module code from a string, and create custom modules and types! Look at the [Loading scripts](https://github.com/inky03/hscript-insanity/wiki/Loading-scripts) page to learn how to implement this, along with a scripted "source" folder similar to the real Haxe language, in your project with HscriptInsanity!

Type definitions are currently limited to what is listed in the [Scripted types](#Scripted-types) section above.

### Abstracts

Abstract and enum abstract features are supported!! See the page [Working with abstracts](Working-with-abstracts) to see what you can or cannot do with abstracts in scripts.

```hx
import flixel.util.FlxColor;

function colorToString(color:FlxColor)
	return '(red: ${color.red} | green: ${color.green} | blue: ${color.blue})';

var color:FlxColor = cast 0xff0040; // you can also use cast(0xff0040, FlxColor)
trace(colorToString(color)); // (red: 255 | green: 0 | blue: 64)
color.green = FlxColor.GREEN.green;
trace(colorToString(color)); // (red: 255 | green: 128 | blue: 64)
```


### `@:structInit` construction support

Classes defined with the `@:structInit` metadata can be constructed in Hscript by passing a struct / JSON object!

> [!WARNING]
> Struct init classes without constructors can still be created by using `new` (unlike Haxe).

```haxe
var pos:insanity.backend.Expr.Position = {origin: 'me', line: 0};
trace(pos); // insanity.backend.Expr.Position
trace(pos.origin); // "me"

function returnPosition():insanity.backend.Expr.Position return {origin: 'not me', line: 1};
var pos = returnPosition();
trace(pos); // insanity.backend.Expr.Position
trace(pos.origin); // "not me"
```


### Imports

The [`import`](https://haxe.org/manual/type-system-import.html) keyword is supported!<br>
You can import types by module or package path (wildcard), like the actual language. Importing a single type, type field, and [module level field](https://haxe.org/blog/module-level-fields/) is also supported, as well as setting aliases!

All bottom level classes like Reflect, Type and your Main app class should similarly also be exposed by default in scripts.

```hx
import sys.*; // sys package wildcard
import Reflect.getProperty as get;

trace(FileSystem.exists('Main.hx'));
trace(get({hi: 123}, 'hi'));
```

You can also import type alias typedefs, and module level fields! Due to Haxe stripping type parameters at runtime, although you can also import struct / json typedefs, their structure isn't enforced at all.

All compile-time type information can be retrieved with [`insanity.backend.TypeCollection.main`](../blob/main/insanity/backend/TypeCollection.hx).


### Using (static extension)

The [`using`](https://haxe.org/manual/lf-static-extension.html) keyword is supported!

Type checking is not enforced due to aforementioned reasons, and may or may not be implemented to some extent in the future.

```hx
using Lambda;

var array:Array<Int> = [1, 2, 3, 4, 5];

array = array.map(function(item:Int) return (item == 3 ? 10 : item));

trace(array); // [1, 2, 10, 4, 5]
```


### Enums

Enums can be imported and created in Hscript, with and without constructors.<br>
[You can also match enums in switch cases!](#pattern-matching)

```hx
// in the source code ...
enum TestEnum {
	Hi(message:String);
	Bye;
}

// in a script ...
import TestEnum;

trace(Hi('hello!!'));
trace(Bye);
```


### String interpolation

Haxe's [string interpolation](https://haxe.org/manual/lf-string-interpolation.html) feature is fully supported!

```hx
var test:Int = 1234;

trace('hello $test ${'can also be nested!! $$${test + 3210}'}');
```


### Pattern matching

Haxe's advanced [switch-case pattern matching features](https://haxe.org/manual/lf-pattern-matching.html) are fully supported!

```haxe
var struct:Dynamic = {name: 'Haxe', rating: 'Awesome'};

trace(switch (struct) {
	case {name: a, rating: b}:
		'$a is $b';
	default:
		'no awesome language found';
}); // Haxe is Awesome
```

### Property accessors

Haxe's [property accessors](https://haxe.org/manual/class-field-property.html) can be defined in variables within scripts and scripted classes!

```hx
var customSetter(default, set):Dynamic = 123;

function set_customSetter(v:Dynamic):Dynamic {
	trace('setting to $v !');
	return customSetter = v;
}

customSetter = 456;
```


### Field access

You can now access fields from modules and types in scripts without having to import them beforehand!

```haxe
trace(haxe.io.Bytes.ofString('hello world').getString(0, 5)); // hello
```


### Regular expression syntax

Haxe's [regular expression syntax](https://haxe.org/manual/std-regex.html) can now be used in Hscript, alternatively to `new EReg()`!

```hx
trace(~/hx/i.replace('HX is Awesome', 'Haxe')); // Haxe is Awesome
```


### Call stack

Program exceptions in Scripts and Modules now throw an `InterpException`, containing more detailed error info, akin to Haxe's exception call stack.

Also imposes a limit for the call stack before throwing a Stack overflow exception, to prevent the program from freezing indefinitely from recursion. This is 200 by default, but can be adjusted with `callStackDepth` in an `Interp` instance!

```
Exception: ouch...
Called from test/TestScript.hxs.crash (test/TestScript.hxs line 2 column 8)
Called from script test/TestScript.hxs (test/TestScript.hxs line 4 column 1)
Called from Main.main (Main.hx line 10 column 3)
```


### Function arguments

- **Rest**
	
	[Rest argument](https://api.haxe.org/haxe/Rest.html) can now be used in functions!
	
- **Optional arguments**
	
	Providing a default value for an argument now treats it as optional, regardless of a `?` preceding the argument name (which is, presumably, unintended behavior in the original library)
	
	A bug where default argument values didn't work as intended in specific conditions is also corrected.
	
	```hx
	function test(?arg = false, arg2 = false) {
		trace(arg);
		trace(arg2);
	}
	```


### Conditionals & defines

Scripts now include the default compilation defines / preprocessor values by default, and you can [include more custom defines](Settings).<br>
Comparisons are now also supported in conditionals, and a small parsing bug with conditionals in the original library has also been fixed!

```haxe
#if (haxe < '4.3.7')
trace('I\'m old!');
#end
```

The `#error` command is also supported (if you ever need to use this).

```haxe
#error 'ouch'
```

### Map declaration

> [!WARNING]
> This only applies to the first level, thus nested maps won't be inferred if empty. (todo ?)

You can now declare empty maps, inferring from type parameters (in the original library, `[]` usually just declares an empty array).

```hx
var map:Map<String, Dynamic> = [];
trace(Type.typeof(map));

var array = [];
trace(Type.typeof(array));
```

[Map comprehension](https://haxe.org/manual/lf-map-comprehension.html) is now also supported, to accompany array comprehension!

```haxe
var map:Map<Int, String> = [for (i in 0 ... 5) i => 'number ${i}'];
```


### Other
- Separating numeric literals by underscores is supported (ex. `1_2_3.4_5` (123.45) and `0xff_00_00` (0xff0000))! See [this test unit](https://github.com/HaxeFoundation/haxe/blob/development/tests/unit/src/unit/TestNumericSeparator.hx) as this feature is undocumented.
    - `i32`, `i64` and `f64` suffixes in numeric literals are not supported however


### Platform-specific
- **HashLink**
  - You can clone classes using `@:hlNative` via [`Patcher`](../blob/main/insanity/macro/Patcher.hx), to fix and make them properly accessible in Hscript (also see the [More flexibility](More-flexibility) page)!
    - Only the `Math` class is patched by default.
  - A limit where calling methods, or instantiating classes with constructors of 9 arguments or more, threw a **"Too many arguments"** error is now circumvented.
    - This fix is also automatically applied to every class via [`Patcher`](../blob/main/insanity/macro/Patcher.hx), when targetting HashLink. If you encounter any compiling errors, please open an issue!

## What's... old

A small list of features that haven't been carried over from the original Hscript library, or have been removed...

- Due to switch cases being changed to have more parity with Haxe, case values that aren't constant no longer work!
	```haxe
	switch ('hi') {
		case ('h' + 'i'): trace('match');
		default: trace('nope');
	}
	```
	The above will work in the original library but throw the error **"Unrecognized pattern"** in this fork (and Haxe as well!)
	You can however, achieve the same goal via [extractors](https://haxe.org/manual/lf-pattern-matching-extractors.html)...
	```haxe
	switch ('hi') {
		case (_ == 'h' + 'i') => true: trace('match');
		default: trace('nope');
	}
	```
- The `hscriptPos` compilation define has been removed... line positions are always tracked in this fork.
- This fork doesn't support Hscript's [`Live`](https://github.com/HaxeFoundation/hscript/blob/master/hscript/Live.hx) class feature, however you can still use [scripted classes](Defining-scripted-types) (which should be more or less similar in concept).
- Hscript's [`Colorizer`](https://github.com/HaxeFoundation/hscript/blob/master/hscript/Colorizer.hx) doesn't exist in this library. It may be implemented eventually!
- `Checker` is currently broken in this fork (sorry...). This will be fixed eventually!