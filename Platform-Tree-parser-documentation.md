Here's how PT generation for `platformtree!()` macro works.

1. [Parser converts][1] the token stream to [node::PlatformTree][2] object. `node::PlatformTree` contains all the nodes for the PT and an additional name-based index.
2. `node::PlatformTree` is passed to [Builder::build()][3].
3. Builder verifies that top-level nodes [are][4] `mcu`, `os` and `drivers`.
4. Builder calls [attach][5] for `mcu` node first.
5. `attach` function finds the actual `attach` implementation for mcu based on the node name and forwards the call, or sets the materializer to one that generates error.
6. Builder calls attach for `os` and `drivers`.
7. Builder [walks over all][17] the nodes in the order of appearance and calls mutators if they are present.
8. Builder [walks over all][18] the dependencies of `mcu::clock` and calls materializers.

Now, the process specifically for lpc17xx mcu. What happens in materializers.

For each child node in mcu, [attach][6] [sets the dependency][7] (so that `mcu` node depends on child nodes) and [calls the corresponding materializer][8].

1. `attach` for clock just [binds][9] the materializer. `mcu::clock` is the primary node that always must be present in PT, everything else depends on it.
2. When called, materializer for clock [verifies node arguments][10], and [resolves][11] all the required values.
3. It must verify that the clock config is reasonable (this code is missing).
4. It [modifies][12] the node by providing `system_frequency` attribute. Other nodes can use it to figure out the system clock.
5. Next it [generates the code][13] item that will be part of the main function. `quote_expr!() helps a lot in here`. Note that you should use simple data structures here and make sure that they get inlined. Use common rust pattern of `new` functions. Try to do all validations in here and skip them in runtime part of the code. Runtime code must be marked as `unsafe` then.
6. Back from clock, we're moving on to timer. It has [a trivial materializer][14] that just verifies the correctness of root `timer` node, actual work is node in subnodes.
7. `Timer` node emits an usable item — the instance of a timer. To do that it first sets the [item type name][15], which must be full-qualified.
8. It uses [a `let` statement][16] to create a local variable. Using node name for variable name is always safe.
9. Next, UART node. UART depends on rx and tx pins but also needs to set those pins up before they are materialized. It uses a [mutator][19] for that. Note that it still resolves all other dependencies.
10. When mutator is called, [it sets up][20] pin `direction` and `function` attributes. That's why there's no need to configure those pins in PT source.

TODO: write about how `os` node is materialized.

[1]: http://zinc.rs/apidocs/src/platformtree/platformtree/parser.rs.html#59-99
[2]: http://zinc.rs/apidocs/platformtree/node/struct.PlatformTree.html
[3]: http://zinc.rs/apidocs/platformtree/builder/struct.Builder.html
[4]: http://zinc.rs/apidocs/src/platformtree/platformtree/builder/mod.rs.html#44-46
[5]: https://github.com/hackndev/zinc/blob/master/platformtree/builder/mcu.rs#L24
[6]: https://github.com/hackndev/zinc/blob/master/src/hal/lpc17xx/platformtree.rs#L29
[7]: https://github.com/hackndev/zinc/blob/master/src/hal/lpc17xx/platformtree.rs#L32
[8]: https://github.com/hackndev/zinc/blob/master/src/hal/lpc17xx/platformtree.rs#L34
[9]: https://github.com/hackndev/zinc/blob/master/src/hal/lpc17xx/system_clock_pt.rs#L24
[10]: https://github.com/hackndev/zinc/blob/master/src/hal/lpc17xx/system_clock_pt.rs#L29
[11]: https://github.com/hackndev/zinc/blob/master/src/hal/lpc17xx/system_clock_pt.rs#L33
[12]: https://github.com/hackndev/zinc/blob/master/src/hal/lpc17xx/system_clock_pt.rs#L89
[13]: https://github.com/hackndev/zinc/blob/master/src/hal/lpc17xx/system_clock_pt.rs#L94
[14]: https://github.com/hackndev/zinc/blob/master/src/hal/lpc17xx/timer_pt.rs#L31
[15]: https://github.com/hackndev/zinc/blob/master/src/hal/lpc17xx/timer_pt.rs#L64
[16]: https://github.com/hackndev/zinc/blob/master/src/hal/lpc17xx/timer_pt.rs#L67
[17]: https://github.com/hackndev/zinc/blob/master/platformtree/builder/mod.rs#L79
[18]: https://github.com/hackndev/zinc/blob/master/platformtree/builder/mod.rs#L90
[19]: https://github.com/hackndev/zinc/blob/master/src/hal/lpc17xx/uart_pt.rs#L37
[20]: https://github.com/hackndev/zinc/blob/master/src/hal/lpc17xx/uart_pt.rs#L112