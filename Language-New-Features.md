# AviSynth Neo New Language Features

Functions as first-class objects.

Example:
```
a = function(int x, int y){ x+y }
MessageClip(String(IsFunction(a))) # true
```

Functions can be passed as arguments, returned, captured with [].

Built-in and plugin functions are not function objects, but func() can wrap them.

New type 'func'.  
Comparison with GRunT: Neo can pass functions directly instead of strings.

Built-ins updated to accept functions: ScriptClip, ConditionalFilter, ConditionalSelect, WriteFile*.

Escaped strings supported with e prefix.
