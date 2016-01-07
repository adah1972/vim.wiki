# Build Vim for Win32

The purpose of this project is to build the latest version of [Vim](http://www.vim.org/) for Win32 quickly. I can now update Vim (under [Cygwin](http://cygwin.com/)) with

    ./sync_vim.sh

I used to build Vim with Visual Studio 2003 .NET, which generates smaller executables than Visual Studio 2012, which I use currently. However, the **directx** feature of Vim requires a newer Visual C++ compiler. Without it, Unicode characters beyond the Basic Multilingual Plane (BMP) cannot be displayed. My experience also shows that there are some display refreshing problems with Vim on Windows, which do not occur when DirectX rendering is enabled. My current set-up is around Visual Studio 2012. If another Visual C++ compiler is used, [build.bat](https://github.com/adah1972/vim/blob/wyw-win32-build/src/build.bat) probably needs to be updated.

When building Vim, I launch *Developer Command Prompt for VS2012*, go to the *src* directory under the Vim root, and then type

    build.bat