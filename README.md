**Right now it is Windows-only! You may make versions for macOS and Linux**

# **Tethys Browser**

Tethys is a browser project made by me, written in C#, C++, and C.

- Includes both WebView2 and Luna (written in C++ and C). To render pages with Luna, append ```luna:``` to the URL, e.g. luna:http://nxhp.pages.dev.
- *Right now, Luna does not render pages well, but you may contribute to the development of Luna!*

![Luna rendering http://nxhp.pages.dev](https://i.imgur.com/NJKQE3q.png)

If you want to contribute, fork this project or make a pull request.

Email: [leoc755@proton.me](mailto:leoc755@proton.me)

Clone with: ```git clone https://github.com/leoc755/Tethys.git```

### **Instructions to compile**

For Luna, run build\_mingw.bat then copy the luna.dll into ../

For Tethys itself, build it within Visual Studio.

**Requires: MinGW, Visual Studio 2026, .NET Framework 4.7.2, and WebView2 Runtime (if not already installed)**