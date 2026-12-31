- **The piano roll example's `host::song_name` native accepts a string literal.** A
  string literal loads as an arena-backed `KStr`, and the native read its argument with
  `Value::as_str`, which accepts only `StaticStr`, so a script passing a literal title
  faulted with a type error. The native now takes the arena context and resolves either
  form through `Value::as_str_with_arena`, and a stale arena string is reported as a
  native error.
