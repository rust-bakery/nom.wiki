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

## Error reporting

As a reminder, here are the basic types of nom:

```rust
#[derive(Debug,PartialEq,Eq,Clone)]
pub enum Err<'a>{
  Code(u32),
  Node(u32, Box<Err<'a>>),
  Position(u32, &'a [u8]),
  NodePosition(u32, &'a [u8], Box<Err<'a>>)
}

#[derive(Debug,PartialEq,Eq)]
pub enum Needed {
  Unknown,
  Size(u32)
}
#[derive(Debug,PartialEq,Eq)]
pub enum IResult<'a,I,O> {
  Done(I,O),
  Error(Err<'a>),
  Incomplete(Needed)
}
```

An error in nom can be either:
- an `u32` error code
- an `u32` error code and a pointer to the next error
- an `u32` error code and an input slice
- an `u32` error code, an input slice and a pointer to the next error

If you need more information on the errors, or want to act on them in the calling code you can use the `error!` combinator. It takes an `u32` error code and a parser as argument. If the child parser returns an error, it will wrap it in another error (a `NodePosition`) with its own error code, and return it directly.

### Early returns

This macro does an **early return**: it will not pass the error to the parent parser like other combinators, but will directly do a `return`, thus exiting the function.

If another `error!` call is present in the parent parsing chain, it will intercept the previously returned error, and wrap it with its own error code.

Here is how it works in practice:

```rust
use std::collections;

named!(err_test, alt!(
  tag!("abcd") |
  preceded!(
    tag!("efgh"),
    error!(
      42,
      chain!(
             tag!("ijkl")              ~
        res: error!(128, tag!("mnop")) ,
        || { res }
      )
    )
  )
));

let a = &b"efghblah"[..];
let b = &b"efghijklblah"[..];


let blah = &b"blah"[..];

let res_a = err_test(a);
let res_b = err_test(b);

assert_eq!(res_a, Error(NodePosition(42, blah, Box::new(Position(0, blah)))));
assert_eq!(res_b, Error(
  NodePosition(42, &b"ijklblah"[..],
    Box::new(NodePosition(128, blah,
      Box::new(Position(0, blah))
    ))
  )
));
```

With this mechanism, you get a chain of error codes and the corresponding positions in the input slice. If the `error!`calls are strategically placed, they can give a lot of information about what happened during parsing.
