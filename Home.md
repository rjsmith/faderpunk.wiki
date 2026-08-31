# My Faderpunk Development Notes

This is my own developer notes, gotchas list, reminders etc for developing on the [ATOV Faderpunk](https://faderpunk.cv/).

Host - specific commands and instructions are for developing on MacOS.

## Faderpunk Basics

Most internal values are represented and manipulated as 12bit unsigned integers in range **0-4095**, stored in `u16` variables

The repo is split into two major parts / crates:
* [faderpunk](https://github.com/ATOVproject/faderpunk/tree/develop/faderpunk) - this is the main firmware and app code, that ONLY builds on the Pi2350 target. You cannot run unit tests in this crate.
* [libfp](https://github.com/ATOVproject/faderpunk/tree/develop/libfp) - this is a library crate that can also be built and run on the host machine for purposes of unit tests. It cannot run any faderpunk firmware or Pi - specific APIs (e.g. it does not have access to the `app.rs` API). Basically, only no_std, vanilla Rust.

## App Development

I would recommend to split your app code into:
1. first write the core algorithm logic implemented in core no_std Rust as importable modules in the libfp crate. Any information required from runtime firmware must be passed in as function arguments (e.g. random numbers).  Use Test-Driven-Development and write unit tests.
2. Create your app code in the [faderpunk/src/apps](https://github.com/ATOVproject/faderpunk/tree/develop/faderpunk/src/apps) folder. Import your app's library code and hook it up to the Faderpunk's parameters, controls and lifecycle events.  Add `info!` macro statements for runtime debugging.

### Rust

Make sure you have latest Rust environment:

```
rustup --update
rustc --version
```

### Logging

In your faderpunk/src/apps/xxx.rs app module:

`use defmt::info;`

then:

`info!("Output some foo integer: {} and some note {:?}", foo, a_note);`

**This does not work in the libfp crate**

### Logging in libfp
You can write and run Rust unit tests in any code in the **libfp** library crate. However, because it is defined with `no_std`, you can't use normal `std` `println!` macros to log out info whilst debugging your code. You also cannot use the `info!` macros because they only work on the Pi target hardware. 

**Solution: Use conditional compilation for logging in no_std**

Add the log crate to your dependencies:

libfp/Cargo.toml
```
[dependencies]
log = { version = "0.4", default-features = false }
# ... your other dependencies ...
```
The log crate is no_std compatible. Then in your library code, use logging macros normally:

libfp/src/lib.rs
```
#![no_std]

use log::{warn};

// ... rest of your code ...
```

For unit tests, add env_logger to dev-dependencies to capture and display the logs:

libfp/Cargo.toml
```
[dev-dependencies]
env_logger = "0.11"
```

Then in your test file, initialize the logger once:

libfp/src/lib.rs
```
#[cfg(test)]
mod tests {
    use super::*;
    use env_logger::Env;

    fn init_logger() {
        // Sets log filter to show all warn (& error) logs.
        let _ = env_logger::Builder::from_env(Env::default().default_filter_or("warn")).is_test(true).try_init();
    }

    #[test]
    fn a_test() {
        init_logger(); // Call this in every test
        ...
    }
```

Then you can add log statements in either the test functions, or in the code under test

```
   ...
   warn!("level {}, threshold {}", level, *threshold);
   ...
```

Run tests with:

bash
```
RUST_LOG=debug cargo test --package libfp --lib -- fp_grids_lib::pattern_generator::tests::test_evaluate_drums --exact --nocapture
```

Why this works:

* The log crate is just a facade—it's no_std compatible and doesn't require allocator
* env_logger is only compiled for tests (in [dev-dependencies])
* When tests run, they execute in std context, so env_logger can actually output the logs
* When the library is used in embedded code, the log calls become no-ops (unless you provide another logger implementation)

### App storage vs local vs "global"
Apps can declare a scene-specific "storage" struct, which is saved and loaded into non-volatile "fram" memory. These are saved and restored when you save and switch Scenes.

Apps can also create globa" thread-safe variables using `app.make_global()`. Use this for sharing mutable state across multiple embassy Futures.

From Chris | ATOV ([discord](https://discord.com/channels/1047508145498509372/1425791895593947177/1465829224085459097)):

> You should not copy storage variables into globals if it’s not necessary. I know this is done a few times in apps but don’t do it 🙂. If you can get away without a global, just use the storage directly. Keep in mind that you probably don’t want to store too often (that’s what we call save).

### App Lifecycle

The firmware will teardown and re-spawn an app in the current layout when:
* Faderpunk is powered on
* App instance is added to a layout
* An App' instance's configuration is changed by a user clicking "Save" on an app's Device Configuration panel

When an app instance is (re-)spawned, the firmware creates the app instance and calls it's run() function. If the global clock is running, the app will start and can update its internal state from the ManagedStorage state (as itr was just before the config change happened). 

From @Chris | ATOV ([discord](https://discord.com/channels/1047508145498509372/1425791895593947177/1474420335582642277)):

>Yes it will be re-spawned
That was a conscious decision as  it makes a whole lot of things a whole lot easier and we don’t really need real time changes in most apps
It’s only the state that is not stored that gets lost

### Clock Events
This is the sequence of Clock:: events  driven from an external MIDI Clock source (ticks of the app.use_clock() ticker shown in square brackets):

1. [0] ClockEvent::Reset
2. [1] ClockEvent::Start
3. [1] ClockEvent::Tick
4. [2] ClockEvent::Tick
...
5. [187] ClockEvent::Tick
6. [187] ClockEvent::Stop 



## Configurator

To build and run the web Configurator locally:

(make sure you have `pnpm` and a Node version installed on your machine at least 18.4)

```
cd <faderpunk repo root>
./gen-bindings.sh
cd configurator
pnpm install
pnpm dev
```

See the Configurator README for more details.

### App Manual Entry

Add or edit app manual entries in the ```<root>/configurator/src/components/ManualTab.tsx``` module.


## Rust Stuff

## Visual Studio Setup

Install extensions:
* rust-analyzer
* Raspberry Pi Pico

## Faderpunk Debug Setup

Faderpunk is a heavily disguised Raspberry Pi Pico 2350. So you need a [Raspberry Pi Debug Probe](https://www.raspberrypi.com/documentation/microcontrollers/debug-probe.html) to help flash dev firmware directly from `cargo run --release` commands and to see logged info! statements.

### Debug Hardware Setup

Unscrew the FP front plate, carefully turn the panel upside down, then wire the debug probe to the Faderpunk as shown in the diagram below. 
Note: Arthur | ATOV [said on discord](https://discord.com/channels/1047508145498509372/1425791895593947177/1462101464171417794) that "Looking at it again the silkscreen is wrong actually". So double-check in case they fix it in future hardware revisions.

<img width="1511" height="1181" alt="image" src="https://github.com/user-attachments/assets/318fd490-48c0-4f1c-932e-6cc6cd250325" />

Debug wiring:
1. Computer to Faderpunk USB, as usual (for power, connection to Configurator, MIDI out etc)
2. Computer to Debug Probe USB
3. Debug Probe 'D' port to Faderpunk serial debug header (see photo). **Be very careful to push the female connectors onto the male pins on the FP as far as they will go .. I think I hadn't pushed them in far enough and I didn't get a debug connection.
4. Once you have tested the connection, I carefully put the faderpunk case back on; the probe wires are thin enough that you can thread them through the edge of the case. I've now had it perma-wired like this for a few months in my home studio, seems to be fine.

On the computer, install:
* probe-rs (`brew install probe-rs`)

To check connection to the Debug Probe, and its connection to Faderpunk, run probe-rs info then you should see this (the "Probing target via SWD" takes a few seconds before it returns the results):

```
✗ probe-rs info
Probing target via JTAG
-----------------------

Error while probing target: The protocol 'JTAG' could not be selected.

Caused by:
    The probe does not support the JTAG protocol.
Probing target via SWD
----------------------

ARM Chip with debug port Default:

Debug Port: DPv3, MINDP, Designer: ARM Ltd
├── 0x2000 Memory Access Port v2 (Coresight Component)
│   ├── 0xe00ff000 ROM Table (Class 1), Designer: ARM Ltd
│   ├── 0xe000e000 Processor debug architecture (ARMv8-M) (Coresight Component)
│   │   └── CPUID
│   │       ├── IMPLEMENTER: ARM Ltd
│   │       ├── VARIANT: 1
│   │       ├── PARTNO: Cortex-M33
│   │       └── REVISION: 0
│   ├── 0xe0001000 DWT architecture (Coresight Component)
│   ├── 0xe0002000 FPB architecture (Coresight Component)
│   ├── 0xe0000000 ITM architecture (Coresight Component)
│   ├── 0xe0041000 ETM architecture (Coresight Component)
│   └── 0xe0042000 CTI architecture (Coresight Component)
├── 0x4000 Memory Access Port v2 (Coresight Component)
│   ├── 0xe00ff000 ROM Table (Class 1), Designer: ARM Ltd
│   ├── 0xe000e000 Processor debug architecture (ARMv8-M) (Coresight Component)
│   │   └── CPUID
│   │       ├── IMPLEMENTER: ARM Ltd
│   │       ├── VARIANT: 1
│   │       ├── PARTNO: Cortex-M33
│   │       └── REVISION: 0
│   ├── 0xe0001000 DWT architecture (Coresight Component)
│   ├── 0xe0002000 FPB architecture (Coresight Component)
│   ├── 0xe0000000 ITM architecture (Coresight Component)
│   ├── 0xe0041000 ETM architecture (Coresight Component)
│   └── 0xe0042000 CTI architecture (Coresight Component)
├── 0x6000 SoC-600 Timestamp Generator (Core Link / Prime Cell / System component)
├── 0x7000 SoC-600 ATB Funnel (Coresight Component)
├── 0x8000 SoC-600 TPIU    (Coresight Component)
├── 0x9000 CTI architecture (Coresight Component)
└── 0x0000 RP235x CoreSight ROM (Coresight Component)
```

If you see this, it means the connection between the Debug Probe and Faderpunk is not correct (double check colour wiring and pin connections):

```
Probing target via JTAG
-----------------------

Error while probing target: The protocol 'JTAG' could not be selected.

Caused by:
    The probe does not support the JTAG protocol.
Probing target via SWD
----------------------

Error showing ARM chip information for Debug Port Default: An error occurred in the communication with an access port or debug port.
...
```

### Debugging

When working on the code for a Faderpunk app, you build and load onto the FP hardware from the faderpunk/ sub-folder of your working copy of the FP git repo:

```bash
cd <faderpunk repo root>
cd faderpunk
cargo run --release
```

If you see output like this from the cargo run --release command after it has successfully built the binary, there is something wrong with the connection between the Debug Probe and the Faderpunk - see above.

```
   Finished `release` profile [optimized + debuginfo] target(s) in 0.09s
     Running `probe-rs run --chip RP235x /Users/richardsmith/Projects/faderpunk/target/thumbv8m.main-none-eabihf/release/faderpunk`
Error: Connecting to the chip was unsuccessful.

Caused by:
    0: An ARM specific error occurred.
    1: An error occurred in the communication with an access port or debug port.
    2: Target device did not respond to request.
```

If everything is OK (code compiled OK and connections all OK), you will the cargo run --release command show "Wiping" then "Installing" progress meters, then it will start running the FP firmware (and your app if you already had it configured in the current app layout):

```
   Running `probe-rs run --chip RP235x /Users/xxxxxx/Projects/faderpunk/target/thumbv8m.main-none-eabihf/release/faderpunk`
      Erasing ✔ 100% [####################] 600.00 KiB @  65.42 KiB/s (took 9s)
  Programming ✔ 100% [####################] 600.00 KiB @  33.48 KiB/s (took 18s)                                                                                         Finished in 27.21s
0.579200 [DEBUG] SET_CONFIGURATION: configured (embassy_usb embassy-usb-0.5.1/src/lib.rs:530)
```

Keep this console open; it will print any ```info!``` logs generated by your app code.

### Troubleshooting Faderpunk firmware crashes using unwrap_or_else()+panic!

TLDR; add unwrap_or_else() code to catch and log the likely underlying root cause of any error, which may have got obscured by higher-level app Errors.
e.g. (original code that replaced root cause error with app-level error is commented out)

```
 async fn send_msg(&mut self, msg: ConfigMsgOut<'_>) -> Result<(), ProtocolError> {
//         let mut out: Vec<u8, { MAX_PAYLOAD_SIZE + PROTOCOL_BYTES }> =
//             to_vec(&msg).map_err(|error| ProtocolError::EncodingError(error))?;
        let mut out: Vec<u8, { MAX_PAYLOAD_SIZE + PROTOCOL_BYTES }> =
            to_vec(&msg).unwrap_or_else(|error| {
                panic!("Error encoding msg {error:?}");
            });
        let payload_len = out.len();
```

## Questions Questions That Need Answering

List of questions about the firmware as I encounter them. If and when I get answers, I will include the answers elsewhere here.

| # | Question | Answers |
| - | -------- | ------- |
| Q2 | Is it possible to use VSCode debugger / GDB to set breakpoints etc? |  |
| Q3 | How to offset a Note variable by <n> semitones? | |

## References

| Link | Notes |
| ---- | ----- |
| [Faderpunk Github](https://github.com/ATOVproject/faderpunk) | Faderpunk firmware |
| [faderpunk-coding Discord](https://discord.com/channels/1047508145498509372/1425791895593947177) | Development-focused faderpunk channel |
