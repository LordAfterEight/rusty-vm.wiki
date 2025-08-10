## Prerequisites
To jump right into using Rusty-VM you need the VM itself and the RvmASM assembler. To get all of these, you have two options:
1. [Build from source](#Build_from_source)
2. [Use prebuilt binaries](#Use_prebuilt_binaries)

## Build from source <a name="Build_from_source"></a>
First you'll need to install Rust and cargo. Do this by running
```shell
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh    # For Linux
winget install rustup    # For Windows
```
Then clone the Rusty-VM repository and ```cd``` into it. When you did that, you should now be in the root of the repository. Build the VM programs by running
```shell
cargo build --workspace --release
```
Now you will need a ROM file so the VM even does anything at all. Without a ROM file it will fail to start. To get a ROM file you're going to need to build one from RvmASM code. To do that you will need the assembler. Build it by ```cd```'ing into the rvmasm subfolder and running
```shell
cargo install --path .
```
You can now use the ```rvmasm``` command to build a ROM file from any ```.rvmasm``` input file like this:
```shell
rvmasm <filename>.rvmasm ROM.bin
```
The first argument is the path to the code file and the second argument is the path to the output file. Make sure the destination of the output file is inside the repository root, otherwise the VM will fail to find it.

**Note: If you don't feel like writing your own RvmASM code, you can use one of the examples in the ```examples``` folder in the repository root**

Now, after doing all of this, you can simply start the VM by running
```shell
cargo run --release
```
in the repository root. This should start the CPU process, which again spawns a GPU process. A window with the name "Rusty-VM" should pop up and, depending on the code, text will appear on it

## Use prebuilt binaries <a name="Use_brebuilt_binaries"></a> (Not possible yet)
Using prebuilt binaries is pretty straightforward: Download the latest version for your operating system from the releases tab and unpack it somewhere. Inside you will find an executable called ```run```, an executable called ```rvmasm```, a folder called ```gpu```, an empty ROM file and an empty RvmASM file.

In your terminal, navigate to the root of the ```Rusty-VM``` folder and run:
```shell
./rvmasm <filename>.rvmasm ROM.bin      # For Linux
rvmasm.exe <filename>.rvmasm ROM.bin    # For Windows
```
This will build a ROM file from the RvmASM code.

**Note: If you don't feel like writing your own RvmASM code, you can use one of the examples in the ```examples``` folder in the repository root**

Finally, to start the VM, simply run the ```run``` executable by double clicking it or launching it from the terminal. This should start the CPU process, which again spawns a GPU process. A window with the name "Rusty-VM" should pop up and, depending on the code, text will appear on it