# Weft

Weft is a waveform viewer for RTL and FPGA work. It opens VCD, FST and GHW files from Verilator, Icarus Verilog, GHDL or whatever else you simulate with, handles thousands of signals without slowing down, and remembers how you had each file set up last time. It's written in Rust with GPUI Kit, runs on macOS, Windows and Linux, and is open source under MIT or Apache-2.0.

![A small RISC-V SoC reading a temperature sensor over I2C, with the UART decoded as text and an audio DAC drawn as analog traces](preview0.png)

## Big dumps are fine

Weft parses the file in the background and only loads a signal once you add it, so the window never locks up while you wait. On my MacBook Pro (M5 Pro), a 720 MB VCD with 20,000 signals and 50 million value changes opens in about half a second. Zooming out to the whole run and scrolling around stays smooth. To find a signal, type a few letters from anywhere in its path.

## Reading buses

Show a bus as hex, binary, octal, signed or unsigned decimal, ASCII, fixed or floating point, a time, or a count of set bits. Invert it, reverse it or Gray-decode it first if you need to. ADC samples, filter outputs and supply rails look better as curves, so any bus or real can be drawn as a stepped or smooth analog trace. You can also split a vector into its bits, shift a row in time, group and color rows, and drop named markers to jump between. Set a baseline to read the time from it to the cursor.

![The core of the SoC executing instructions, named by a value map, with the bus addresses named by peripheral register](preview1.png)

## Names instead of numbers

A value map gives the values of a bus names, such as the states of a state machine, and colors if you like. Maps use GTKWave's translate filter format, so you can reuse the ones you have. When a table isn't enough, a filter program can name values on the fly, like a disassembler on an instruction bus. Drop a `weft.toml` at the top of your repo and every waveform in it opens with the same maps, filters and decoders.

## Protocol decoders

Pick the wires of a UART, SPI or I2C bus, add a decoder, and the bytes, words or frames show up as rows of their own. Framing and parity errors and transfers cut short are flagged. There's a valid/ready decoder that marks every transfer and stall, and for anything homegrown you can write a decoder in any language: it reads signal changes on stdin and prints what it decoded. Programs that come with a view or project file only run once you've said you trust that folder.

![An SPI flash answering its JEDEC ID command, decoded byte by byte](preview2.png)

## Your view sticks around

Weft remembers the signals, formats, groups and markers of each file, and keeps them when you rerun the simulation. Save a view to a file to keep it or send it to someone. GTKWave save files open directly, with their groups, formats, markers and translate filters.

## Scriptable

The `weft` command talks to the window you already have open, so a Makefile, a test runner or your editor can open a file, add signals by path or glob, jump to a time, set markers and reload after a run. Every command sets an exit code, so a script notices when a signal doesn't exist. Other programs can send the same commands as JSON over a local socket.

[Website](https://weft.fnord.tech) · [Source code](https://github.com/lukad/weft)
