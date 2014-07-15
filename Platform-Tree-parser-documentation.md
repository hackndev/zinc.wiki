Here's how PT generation for `platformtree!()` macro works.

1. [Parser converts][1] the token stream to [node::PlatformTree][2] object. `node::PlatformTree` contains all the nodes for the PT and an additional name-based index.
2. `node::PlatformTree` is passed to [Builder::build()][3].
3. Builder verifies that top-level nodes [are][4] `mcu`, `os` and `drivers`.
4. Builder calls [attach][5] for `mcu` node first.

[1]: http://zinc.rs/apidocs/src/platformtree/platformtree/parser.rs.html#59-99
[2]: http://zinc.rs/apidocs/platformtree/node/struct.PlatformTree.html
[3]: http://zinc.rs/apidocs/platformtree/builder/struct.Builder.html
[4]: http://zinc.rs/apidocs/src/platformtree/platformtree/builder/mod.rs.html#44-46
[5]: https://github.com/hackndev/zinc/blob/master/platformtree/builder/mcu.rs#L24