# godot-rust-template
> Create games with Godot game engine using the Rust programming language! 

## General Information
- this template bootstraps your [Godot](https://godotengine.org/) project using [Rust](https://www.rust-lang.org/) as your primary language for development.

## Setup
- make sure you have [cargo-generate](https://github.com/ashleygwilliams/cargo-generate) installed.
- install [Godot](https://godotengine.org/downloads)

### On Linux
- The binary `godot` should be visible on `$PATH`, if not then depending how you installed Godot (by using your distro's package manager or downloaded godot from the main website), symlink it in the `/usr/local/bin` folder. For example...
```shell
$ sudo ln -s /path/to/where/its/installed/Godot /usr/local/bin/godot
```

### On MacOS X
- Install Xcode via the App Store
```shell
$ sudo xcode-select --switch /Applications/Xcode.app
$ brew install coreutils
```
- Put `/usr/local/opt/coreutils/libexec/gnubin` at the top of `/etc/paths` file
- The binary `godot` should be visible on `$PATH`, if not then depending how you installed Godot (by using brew or downloaded godot from the main website), symlink it in the `/usr/local/bin` folder. For example...
```shell
$ sudo ln -s /usr/local/Caskroom/godot/3.2.3/Godot.app/Contents/MacOS/Godot /usr/local/bin/godot
```

### On Windows
- Install make
```shell
> choco install make
```
- Install coreutils from chocolatey
```shell
> choco install gnuwin32-coreutils.install
````
-  Then add C:\Program Files (x86)\GnuWin32\bin to `$Path`
- The binary `godot` should be visible on `$Path`, if not then depending how you installed Godot (by using choco or downloaded godot from the main website), symlink it in the `C:\ProgramData\chocolatey\bin` folder. For example...
```shell
$ mklink C:\ProgramData\chocolatey\bin\godot C:\path\to\where\godot\is\installed\godot.exe
```

## Usage
- run this commands on your terminal
```shell
$ cargo generate --git https://github.com/godot-rust/godot-rust-template --name my-awesome-game
$ cd my-awesome-game
$ make run
```
- enjoy! :godmode:

> Please take note that it also generates a `export_presets.cfg` file for you, you might want to put that on `.gitignore` if you are planning to put confidential data in it...
C:\ProgramData\chocolatey\bin
## Building and Exporting

These commands allows you to `build` the library and `export` it to a game.

### for Linux

```shell
$ make build-i686-unknown-linux-gnu-debug
$ make export-i686-unknown-linux-gnu-debug

$ make build-i686-unknown-linux-gnu-release
$ make export-i686-unknown-linux-gnu-release

$ make build-x86_64-unknown-linux-gnu-debug
$ make export-x86_64-unknown-linux-gnu-debug

$ make build-x86_64-unknown-linux-gnu-release
$ make export-x86_64-unknown-linux-gnu-release
```

### for Android

To be able to deploy the game to your phone or publish it to Google Play, keystore files must be created first.

```shell
$ make create-debug-keystore
$ make create-release-keystore

$ make build-aarch64-linux-android-debug
$ make export-aarch64-linux-android-debug

$ make build-aarch64-linux-android-release
$ make export-aarch64-linux-android-release

$ make build-armv7-linux-androideabi-debug
$ make export-armv7-linux-androideabi-debug

$ make build-armv7-linux-androideabi-release
$ make export-armv7-linux-androideabi-release

$ make build-i686-linux-android-debug
$ make export-i686-linux-android-debug

$ make build-i686-linux-android-release
$ make export-i686-linux-android-release

$ make build-x86_64-linux-android-debug
$ make export-x86_64-linux-android-debug

$ make build-x86_64-linux-android-release
$ make export-x86_64-linux-android-release
```

### for MacOS

```shell
$ make build-x86_64-apple-darwin-debug
$ make export-x86_64-apple-darwin-debug

$ make build-x86_64-apple-darwin-release
$ make export-x86_64-apple-darwin-release
```

### for iOS

```shell
$ make build-aarch64-apple-ios-debug
$ make export-aarch64-apple-ios-debug

$ make build-aarch64-apple-ios-release
$ make export-aarch64-apple-ios-release
```

### for Windows
```shell
> make build-i686-pc-windows-gnu-debug
> make export-i686-pc-windows-gnu-debug

> make build-i686-pc-windows-gnu-release
> make export-i686-pc-windows-gnu-release

> make build-x86_64-pc-windows-gnu-debug
> make export-x86_64-pc-windows-gnu-debug

> make build-x86_64-pc-windows-gnu-release
> make export-x86_64-pc-windows-gnu-release

> make build-i686-pc-windows-msvc-debug
> make export-i686-pc-windows-msvc-debug

> make build-i686-pc-windows-msvc-release
> make export-i686-pc-windows-msvc-release

> make build-x86_64-pc-windows-msvc-debug
> make export-x86_64-pc-windows-msvc-debug

> make build-x86_64-pc-windows-msvc-release
> make export-x86_64-pc-windows-msvc-release
```

> Please take note that in the run target of the Makefile, remove the make command of the windows toolchain that you will **not** use (either msvc or gcc) and then in the godot/native/game.gdnlib file, comment/uncomment the Windows entry accordingly.

## Contributing
PRs are welcome! :smile:, please see the [contribution guidelines](https://github.com/godot-rust/godot-rust/blob/master/CONTRIBUTING.md)

## License
[MIT License](https://github.com/godot-rust/godot-rust-template/blob/master/LICENSE)
