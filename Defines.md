HscriptInsanity has a few compilation defines for debugging / setting purposes

### `insanity.verbose`

Logs information / stats to the console during compilation.

<img width="443" height="132" alt="image" src="https://github.com/user-attachments/assets/938a8b00-c449-422b-ae04-9d3e824924cf" />

### `insanity.verboseFull`

Like `insanity.verbose`, but also logs progress from the build macros, and is more debugging oriented.<br>
This information will also be logged if Haxe's `verbose` compilation flag is enabled, regardless of including these specific defines.

<img width="719" height="162" alt="image" src="https://github.com/user-attachments/assets/9e62eba4-2e20-4799-aa26-ecc227925ca5" />

### `insanity.noScriptableTypes`

Disables scripted classes and types.<br>
This will not remove the `Module` and `Environment` classes, or the scriptable build macros entirely (for leniency), but warnings will be logged if they're used in code when `insanity.verbose` is on.

### `insanity.scriptableTypes`

Inverse of `insanity.noScriptableTypes`. This define is only meant for use in source code for conditional compilation.<br>
Since scripted classes / types are already on by default, manually setting this will have no effect.
