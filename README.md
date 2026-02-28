# Éditeur de Liens

UGA systems project — a basic linker in C. Reads and merges ELF object files step by step.

## What it does

The project is split into several steps, each adding a layer of functionality:

- **Step 1** — Read and display the ELF header of an object file
- **Step 2** — Display the section headers
- **Step 3** — Display the content of a specific section
- **Step 4** — Display the symbol table
- **Step 5** — Display relocation entries
- **Step 7** — Merge symbol tables from two object files
- **Step 8** — Merge relocation tables
- **Step 9** — Full merge: combine two object files into one `.o` output

## Build

You'll need `autoconf`, `automake`, and `gcc` (32-bit support required).
```bash
autoreconf -vif
CFLAGS='' ./configure
make
```

## Usage

Each step has its own binary under `project_folder/`:
```bash
./project_folder/etape1_ehdr Examples_fusion/file1.o
./project_folder/etape2_elf_display_sec Examples_fusion/file1.o
./project_folder/etape3_display_section Examples_fusion/file1.o 1
./project_folder/etape4_display_symtab Examples_fusion/file1.o
./project_folder/etape5_display_reloc Examples_fusion/file1.o
./project_folder/etape7_merge_symbols Examples_fusion/file1.o Examples_fusion/file3.o
./project_folder/etape8_merge_realocation Examples_fusion/file1.o Examples_fusion/file3.o
./project_folder/etape9_merge_relocations Examples_fusion/file1.o Examples_fusion/file2.o merged_output.o
```

## Running tests

Each step has a corresponding test script:
```bash
./project_folder/Tests/p1.sh
# ... through p9.sh
```

## Notes

Targets 32-bit ELF files, so on a 64-bit machine you'll need `gcc-multilib` (`sudo apt install gcc-multilib` on Debian/Ubuntu).

## License

GPL-3.0
