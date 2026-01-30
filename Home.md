# My Faderpunk Development Notes

This is my own developer notes, gotchas list, reminders etc for developing on the [ATOV Faderpunk](https://faderpunk.cv/)

## Faderpunk Basics

Most internal values are represented and manipulated as 12bit unsigned integers in range **0-4095**, stored in `u16` variables

The repo is split into two major parts / crates:
* [faderpunk](https://github.com/ATOVproject/faderpunk/tree/develop/faderpunk) - this is the main firmware and app code, that ONLY builds on the Pi2350 target. You cannot run unit tests in this crate.
* [libfp](https://github.com/ATOVproject/faderpunk/tree/develop/libfp) - this is a library crate that can also be built and run on the host machine for purposes of unit tests. It cannot run any faderpunk firmware or Pi - specific APIs (e.g. it does not have access to the `app.rs` API). Basically, only no_std, vanilla Rust.

## App Development

I would recommend to split your app code into:
1. first write the core algorithm logic implemented in core no_std Rust as importable modules in the libfp crate. Any information required from runtime firmware must be passed in as function arguments (e.g. random numbers).  Use Test-Driven-Development and write unit tests.
2. Create your app code in the [faderpunk/src/apps](https://github.com/ATOVproject/faderpunk/tree/develop/faderpunk/src/apps) folder. Import your app's library code and hook it up to the Faderpunk's parameters, controls and lifecycle events.  Add `info!` macro statements for runtime debugging.

### Logging

In your faderpunk/src/apps/xxx.rs app module:

`use defmt::info;`

then:

`info!("Output some foo integer: {} and some note {:?}", foo, a_note);`

**This does not work in the libfp crate**




### App storage vs local vs "global"
Apps can declare a scene-specific "storage" struct, which is saved and loaded into non-volatile "fram" memory. These are saved and restored when you save and switch Scenes.

Apps can also create a "global" thread-safe variable using `app.make_global()`. Use this for sharing mutable state across multiple embassy Futures.

From Chris | ATOV ([discord](https://discord.com/channels/1047508145498509372/1425791895593947177/1465829224085459097)):

> You should not copy storage variables into globals if it’s not necessary. I know this is done a few times in apps but don’t do it 🙂. If you can get away without a global, just use the storage directly. Keep in mind that you probably don’t want to store too often (that’s what we call save).

## Rust Stuff

## Visual Studio Setup

Install extensions:
* rust-analyzer
* Raspberry Pi Pico




## Questions. Questions That Need Answering

List of questions about the firmware as I encounter them. If and when I get answers, I will include the answers elsewhere here.

| # | Question | Answers |
| - | -------- | ------- |
| 1 | How to output logs in libfp code? |         |

## References

| Link | Notes |
| ---- | ----- |
| [Faderpunk Github](https://github.com/ATOVproject/faderpunk) | Faderpunk firmware |
| [faderpunk-coding Discord](https://discord.com/channels/1047508145498509372/1425791895593947177) | Development-focused faderpunk channel |
