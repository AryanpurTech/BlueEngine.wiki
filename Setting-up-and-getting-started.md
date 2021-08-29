## Setup

To start, we need to setup the framework first. This guide expects you to know basics of Rust. If not, start [here](https://rust-lang.org)

Fortunately, the installation is very simple; thanks to rust's ecosystem. Because we're using Rust, make sure you have it [installed](https://www.rust-lang.org/tools/install) and working properly along `cargo`.

## Examples

If you'd like to try testing the engine before starting to work with it, you'd need to download/clone the repository.

```bash
git clone https://github.com/ElhamAryanpur/BlueEngine

cd BlueEngine 
```

After that, you can try running examples that are currently provided. For example, let's try running Triangle example that shows a white-ish triangle on your screen:

```
cargo run --example triangle
```

Cargo will download dependencies, setup the engine, and run the example. After it's all done, a window will appear with the triangle in middle. If you can't see a triangle, make sure to keep your drivers up-to-date. If any errors were shown on console and you think might be source of the problem, feel free to [open a new issue](https://github.com/ElhamAryanpur/BlueEngine/issues) and I'll look into it.

The [examples](https://github.com/ElhamAryanpur/BlueEngine/tree/master/examples) folder provides valuable examples of how the engine can be used. More examples will be added as the time goes. Although the API is unstable now, the examples 

For starting from scratch, firstly let's create a new rust project:

```bash
cargo init --bin blue_graphics
```

After that's taken care of, open `cargo.toml` and add the crate under dependencies:

```toml
[dependencies]
blue_engine = "*"
```

Then run:

```bash
cargo build
```

This should now install Blue Engine and all it's dependencies. After it's done building without errors, we should be ready to get started.

Note that, the development platform as the time of writing this guide have only Windows x64 and Linux-based OS x64 tested. Our GitHub CI also tests under those two primary development platforms. But fear not, the target and development platforms are not limited to these. Apple based system don't have first party support as of yet, but contributions are welcome.

Also note that, for debug and testing, make sure to have at least around 15GiB to 20GiB of free space... the debug build can get very big quickly so be aware of that!

If you encounter any errors that are related to our framework, feel free to open an [issue](https://github.com/BlueMazar/BlueEngine/issues) and we'll be right there to fix ASAP!

Alright, now that we're done with that, let's get the exciting work started! Firstly, we will create a new window so that later we can draw under it!

Creating window traditionally for such purposes are very daunting task... But fortunately for us, the Blue Engine already took care of it! Firstly, open the `main.rs` file under `src` folder, and paste below in it:

```rust
use blue_engine::{
    definitions::{                 // 0
        KeyboardKeys,              // 1
        Vertex,                    // 2
        WindowCallbackEvents,      // 3
        WindowDescriptor,          // 4
    },
    window,                        // 5
};

fn main(){
  window::new(                             // 6
    WindowDescriptor::default().unwrap(),  // 7
    move |render, events| {}               // 8
  );
}
```

0. We're getting some `functions` and `structures`.
1. This `structure` contains keyboard key codes. Will be needed later.
2. Will be needed later for drawings.
3. Will contain callback events for the window. More on this later.
4. This struct will contain basic information about the window itself, like the window width, height, title, decorations (minimize, maximize, ... keys along the bar), and resizable.
5. Functions related to the window creation.
6. Here we create a new window by calling the `new` function.
7. We choose default window settings. Though these can be customized and changed, but for now, it should do the work.
8. Here exist our callbacks and all other work we do. for now, we leave it as that.

After you're done, you can run:

```bash
cargo run
```

You should now see a black window! Congratulations you just created your first window using Blue Engine!

This guide ends here, visit other pages for more guide! Good luck 🤞!
