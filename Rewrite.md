Rewrite, with a more concise structure in mind...

  * $ctor -- ALWAYS a function or class. try { new $ctor(...) } catch(e) { $ctor(...) }
  * $typeof -- ONLY underlying type object. $type decomposes into $typeof=[$type]
    * May be Schisma. If so, read that Schisma's $typeof to get underlying type.
  * $validation -- same as before. undefined if none passed.
  * $default -- same as before. undefined if none passed.
  * $required -- true default.
  * validate -- should start by iterating $typeof and then checking for type mismatch within that.

Validation errors are largely okay, although the large error tree is a bit extreme.