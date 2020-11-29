What is this?
-------------

This is a fork of [VICE](https://vice-emu.sourceforge.io/), the Versatile Commodore Emulator. I had trouble getting it to build on my machine, so I made this repository to patch some minor compile issues. See commit history.

Building
--------

First, you should obtain xa65, the 6502 cross-assembler. Get the tarball from http://www.floodgap.com/retrotech/xa/.

    tar -xzvf xa-2.3.11.tar.gz
    cd xa-2.3.11

    # override the default installation /usr/local to avoid the need for sudo
    make
    make DESTDIR=$HOME/usr/local install

    # ensure ~/usr/local/bin is in your PATH
    # you should now have the 'xa' executable
    which xa

To build VICE:

    cd vice
    ./configure --prefix=$HOME/usr/local --disable-debug
    make
    make install

Now run `x64sc`.