# Writing your first kernel
In this tutorial, you will see how you can create a basic 64-bit kernel displaying "hello" in C
## Building a cross-compiler
The first step is to build a cross-compiler, in this guide I will use `x86_64-elf-gcc`
<br>
To install x86_64-elf-gcc,you have to build it from source. For Arch users it's available in the AUR (x86_64-elf-gcc)
## Starting to code!
Start by creating a file called `kernel.c`, it will be used as the main file in this tutorial.
<br>
First off we need to include the appropriate headers, in this case `stdint.h` and `stivale.h` (file will be created later)
```C
 #include <stdint.h>
 #include <stivale.h>
```
We'll then add colors to our kernel! For more info on VGA colors : [wikipedia.org](https://en.wikipedia.org/wiki/Video_Graphics_Array)
```C
 #define VGA_ADDRESS 0xb8000
 #define VGA_COLOR(character, color) ((uint16_t) (character) | (uint16_t) (color) << 8)`
 #define VGA_BLACK        0
 #define VGA_BLUE         1
 #define VGA_GREEN        2
 #define VGA_CYAN         3
 #define VGA_RED          4
 #define VGA_PURPLE       5
 #define VGA_BROWN        6
 #define VGA_GRAY         7
 #define VGA_DARK_GRAY    8
 #define VGA_LIGHT_BLUE   9
 #define VGA_LIGH_GREEN   10
 #define VGA_LIGHT_CYAN   11
 #define VGA_LIGHT_RED    12
 #define VGA_LIGHT_PURPLE 13
 #define VGA_YELLOW       14
 #define VGA_WHITE        15
```
And lastly you'll need to create a stack for bootstrapping the kernel
```C
static char stack[4096] = {0};

__attribute__((section(".stivalehdr"), used))
struct stivale_header header = {
    .stack = (uintptr_t)stack + sizeof(stack),
    .framebuffer_bpp = 0,
    .framebuffer_width = 0,
    .framebuffer_height = 0,
    .flags = 0,
    .entry_point = 0
};

void _start(struct stivale_struct *bootloader_data) {
    volatile uint16_t *vga_buffer = (uint16_t*)VGA_ADDRESS;
    vga_buffer[0] = VGA_COLOR('h', VGA_GREEN);
    vga_buffer[1] = VGA_COLOR('e', VGA_GREEN);
    vga_buffer[2] = VGA_COLOR('l', VGA_GREEN);
    vga_buffer[3] = VGA_COLOR('l', VGA_GREEN);
    vga_buffer[4] = VGA_COLOR('o', VGA_GREEN);
    asm volatile ("hlt");
}
```

## Why _start() and not main() ?
By default, assembly code calls the _start() function, not the default C function main(), We can change that in another file later on.

## What does "hlt" in assembly mean?
 In assembly language `hlt`instruction which halts the central processing unit (CPU) until the next external interrupt is fired.

## Adding limine as a bootloader!
Limine is a small 64-bit bootloader with cool features, let's add it to the kernel so that we can boot. First clone the limine repo using `git clone https://github.com/limine-bootloader/limine` and that's it! Next create a file called `stivale.h` this will define the stack pointer that's going to be loaded.
```C
struct stivale_header {
	//stack pointer that's going to be loaded
    uint64_t stack;
    // Flags
    // bit 0   0 = text mode,   1 = graphics mode
    uint16_t flags;
    uint16_t framebuffer_width;
    uint16_t framebuffer_height;
    uint16_t framebuffer_bpp;
	uint64_t entry_point;
} __attribute__((packed));

struct stivale_module {
    uint64_t begin;
    uint64_t end;
    char     string[128];
    uint64_t next;
} __attribute__((packed));

struct stivale_struct {
    uint64_t cmdline;
    uint64_t memory_map_addr;
    uint64_t memory_map_entries;
    uint64_t framebuffer_addr;
    uint16_t framebuffer_pitch;
    uint16_t framebuffer_width;
    uint16_t framebuffer_height;
    uint16_t framebuffer_bpp;
    uint64_t rsdp;
    uint64_t module_count;
    uint64_t modules;
    uint64_t epoch;
    uint64_t flags;       // bit 0: 1 if booted with BIOS, 0 if booted with UEFI
} __attribute__((packed));
```
Now to configure limine to boot our kernel we need to create a file called `limine.cfg` with this content: 
```
TIMEOUT=5

:OS
PROTOCOL=stivale

KERNEL_PATH=bios://:0/kernel.elf
KERNEL_PROTO=stivale
```
## Writing a linker script
The Linker Script is a text file made up of a series of Linker directives which tell the Linker where the available memory is and how it should be used.
in our case our `linker.ld` file should look like this:
``` 
ENTRY(_start)

SECTIONS
{
    kernel_phys_offset = 0xffffffff80000000;
    . = kernel_phys_offset + 0x100000;

    .stivalehdr ALIGN(4K) :
    {
        KEEP(*(.stivalehdr))
    }

    .text ALIGN(4K) :
    {
        KEEP(*(.text*))
    }

    .rodata ALIGN(4K) :
    {
        KEEP(*(.rodata*))
    }

    .data ALIGN(4K) :
    {
        KEEP(*(.data*))
    }

    .bss ALIGN(4K) :
    {
        KEEP(*(COMMON))
        KEEP(*(.bss*))
    }
}
```
## Building it all using a Makefile
if you never dealt with Makefiles before, it's time you start to!
<br>
A makefile is a file containing a set of directives used by a make build automation tool to generate a target/goal.
<br>
To create a makefile,create a file called `Makefile`
We'll now write it so that it creates a virtual disk with our OS and limine installed in it.
!! Make sure that your kernel.c and `stivale.h` files are in a directory called `src` as defined by the Makefile !!
```
CFILES    := $(shell find src/ -type f -name '*.c')
CC         = gcc
LD         = ld
OBJ       := $(CFILES:.c=.o)
KERNEL_HDD = build/disk.hdd
KERNEL_ELF = kernel.elf

CFLAGS = -O2 -pipe -Wall -Wextra

CHARDFLAGS := $(CFLAGS)               \
	-std=gnu99                     \
	-masm=intel                    \
	-fno-pic                       \
	-mno-sse                       \
	-mno-sse2                      \
	-mno-mmx                       \
	-mno-80387                     \
	-mno-red-zone                  \
	-mcmodel=kernel                \
	-ffreestanding                 \
	-fno-stack-protector           \
	-Isrc/                         \

LDHARDFLAGS := $(LDFLAGS)        \
	-static                   \
	-nostdlib                 \
	-no-pie                   \
	-z max-page-size=0x1000   \
	-T src/linker.ld

.PHONY: clean
.DEFAULT_GOAL = $(KERNEL_HDD)

disk: $(KERNEL_HDD)
run: $(KERNEL_HDD)
	qemu-system-x86_64 -m 2G -hda $(KERNEL_HDD)

%.o: %.c
	$(CC) $(CHARDFLAGS) -c $< -o $@

$(KERNEL_ELF): $(OBJ)
	$(LD) $(LDHARDFLAGS) $(OBJ) -o $@

limine/limine-install:
	$(MAKE) -C limine/ limine-install

$(KERNEL_HDD): $(KERNEL_ELF) limine/limine-install
	-mkdir build
	rm -f $(KERNEL_HDD)
	dd if=/dev/zero bs=1M count=0 seek=64 of=$(KERNEL_HDD)
	parted -s $(KERNEL_HDD) mklabel msdos
	parted -s $(KERNEL_HDD) mkpart primary 1 100%
	echfs-utils -m -p0 $(KERNEL_HDD) quick-format 32768
	echfs-utils -m -p0 $(KERNEL_HDD) import $(KERNEL_ELF) $(KERNEL_ELF)
	echfs-utils -m -p0 $(KERNEL_HDD) import limine.cfg limine.cfg
	limine/limine-install limine/limine.bin $(KERNEL_HDD)

clean:
	rm -f $(KERNEL_HDD) $(KERNEL_ELF) $(OBJ)
```
## Compiling
Now compile the kernel using `make`, then run it using `qemu-system-x86_64 build/disk.hdd` and that's it!

## This tutorial is based off [this github repo](https://github.com/osdev-wiki/limine-barebones)