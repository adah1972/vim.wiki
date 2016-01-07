# Build Vim for Win32

The purpose of this project is to build the latest version of [Vim](http://www.vim.org/) for Win32 quickly. I can now update Vim (under [Cygwin](http://cygwin.com/)) with

    ./sync_vim.sh

I use Visual Studio 2012. I can build Vim for Win32 by launching a **Developer Command Prompt for VS2012**, go to the **src** directory under the Vim root, and type

    build.bat