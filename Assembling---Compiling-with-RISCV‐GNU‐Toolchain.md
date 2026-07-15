Before building with riscv-gnu-toolchain, run this 
```
# Add following line to .bashrc file
export PATH=/opt/riscv/bin:$PATH

riscv64-unknown-elf-gcc -o output_file_name input_file.s -static -nostartfiles

```