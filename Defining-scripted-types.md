HscriptInsanity supports defining types (such as classes or enums) within scripts! Below is a comprehensive list of what you can do with this library...

## Supported types in Hscript

Currently, you can define the following types in scripts...
- [x] [**Classes**](https://haxe.org/manual/types-class-instance.html)
  - [ ] [Abstract classes](https://haxe.org/manual/types-abstract-class.html)
- [x] [**Interfaces**](https://haxe.org/manual/types-interfaces.html)
- [x] [**Enums**](https://haxe.org/manual/types-enum-instance.html)
- [x] [**Typedefs**](https://haxe.org/manual/type-system-typedef.html)
  - [x] **Alias**
  - [x] **Struct / json**[*](#Limitations)
- [X] [Abstracts](https://haxe.org/manual/types-abstract.html)
  - [X] [Enum abstracts](https://haxe.org/manual/types-abstract-enum.html)

Support for currently unsupported types is planned to be introduced in the near future.<br>
[Defining fields at module level](https://haxe.org/blog/module-level-fields/) is also supported within scripted modules!

## Scripts

You can simply declare types within your scripts!

```haxe
class Message {
	public var text:String;
	
	public function new(text:String) { this.text = text; }
	
	public function alert():String { trace(text); }
}

new Message('hello world!').alert(); // hello world!
```

The code example above should work correctly in a script.<br>
The only caveat to doing this is that script defined types can't be imported in any other scripts by default (maybe obviously).

## Modules

Modules work (almost) exactly the same you would expect in Haxe!<br>
Look at the [Loading scripts](https://github.com/inky03/hscript-insanity/wiki/Loading-scripts) page to learn how to implement modules in your project.

## Limitations
A handful of the issues below arise from type parameters being stripped at runtime.

- Abstracts
  - **Still rather experimental!!!** You might encounter bugs or inconsistent behaviors for the time being, but they're still being fixed.
  - Typing may be degraded. This is also the case when using [compiled abstracts](Working-with-abstracts#Limitations).

- Typedefs
  - Struct / json typedefs are parsed without errors but are not enforced or checked at runtime.