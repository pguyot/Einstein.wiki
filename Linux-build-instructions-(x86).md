NB: this is NOT for cross-compilation.

# Prerequisites
1. `gcc` and `g++`
2. Jam 2.5.
3. 32-bit development libraries (`i386` or `i686` architecture, depending on your distribution) for:
  1. `glibc`
  2. `libX11`, `libXau`, `libffi`
4. If you want sound, then you at least need ALSA libraries installed.  You may also want to install the native `portaudio` or `ao` libraries for your distribution (not required).
5. Your legally obtained `717006.rom` file.

# Compiling

1. Clone the Einstein repo somewhere.
2. `cd [repo-dir]/K/_Build_/Jam`
3. `jam -starget=linux` to build the K libraries.  It will give you an error at the end about not being able to link `tests.cp.o` but `build.LINUX/libk.a` should exist.
4. `cd [repo-dir]/_Build_/Jam`
5. Default build with included (old!) PortAudio: `jam -starget=linux`
6. Build with system-provided PortAudio libs: `jam -starget=linux -snativeportaudio=yes`
7. If you also want to try or use `libao`, add `-ssoundao=yes` as an option

You will get `build.LINUX/einstein` which is the emulator with a CLI interface.

# Running

Recommended that you create the `$HOME/.einstein/` directory and put your `717006.rom` there, and then set the environment variable EINSTEIN_HOME, eg. `EINSTEIN_HOME=$HOME/.einstein/`

Assuming you are still in `[repo-dir]/_Build_/Jam`, run the emulator as:

`EINSTEIN_HOME=$HOME/.einstein/ build.LINUX/einstein`

If you want sound, try adding `--audio=portaudio` or `--audio=ao` depending on what you compiled in.