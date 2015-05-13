# Error management

Parser combinators are useful tools to build parsers, but they are notoriously bad at error reporting. This happens because a tree of parser acts as a single parser, and the only error you get will come from the root parser.

This is especially annoying while developing, since you cannot know which parser failed, and why.

Nom provides a few tools to help you in reporting errors and debugging parsers.

## Debugging macros

There are two macros that you can use to check what is happening while you write your parsers: `dbg!` and `dbg_dmp!`.

They take a parser or combinator as input and, if it returns an `Error` or `Incomplete`, will print the result and the parser passed as argument. It will return the result unmodified, so it can be added and removed from your parser without any impact.

```rust
#[macro_use] extern crate nom;

fn main() {
  named!(f, dbg!( tag!( "abcd" ) ) );

  let a = &b"efgh"[..];
  f(a);
}
```

Result:

```
Error(Position(0, [101, 102, 103, 104])) at l.5 by ' tag ! ( "abcd" ) '
```

The result sent by `dbg_dmp!` is slightly different:

```rust
#[macro_use] extern crate nom;

fn main() {
  named!(f, dbg_dmp!( tag!( "abcd" ) ) );

  let a = &b"efghijkl"[..];
  f(a);
}
```

It will print, along with the result and the parser, a hexdump of the input buffer passed to the parser.

```
Error(Position(0, [101, 102, 103, 104, 105, 106, 107, 108])) at l.5 by ' tag ! ( "abcd" ) '
00000000        65 66 67 68 69 6a 6b 6c         efghijkl
```
