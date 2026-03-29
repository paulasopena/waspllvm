Install in ubuntu to get LLVM version 21: 
```
wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | sudo apt-key add -
sudo apt-add-repository "deb http://apt.llvm.org/jammy/ llvm-toolchain-jammy-21 main"
sudo apt-get update
sudo apt-get install -y llvm-21 llvm-21-dev llvm-21-tools clang-21
```
It will install everything in `/usr/lib/llvm-21`

```
#This is to build the plugin ./libHelloWorld.so 
export LLVM_DIR=/usr/lib/llvm-21
cmake -DLT_LLVM_INSTALL_DIR=$LLVM_DIR /home/paulasopenacoello/Desktop/msc/thesis/waspllvm/src
make

# Generate an LLVM test file with clang to obtain IR
/usr/lib/llvm-21/bin/clang -O1 -S -emit-llvm /home/paulasopenacoello/Desktop/msc/thesis/waspllvm/inputs/input_for_hello.c -o input_for_hello.ll

# Run the pass
/usr/lib/llvm-21/bin/opt -load-pass-plugin ./libHelloWorld.so -passes=hello-world -disable-output input_for_hello.ll
```
