# Install-SDL-Mac-Xcode

Who to install SDL on Xcode for C

Simple Directmedia Layer

## Download SDL.dmg 

Go to this [website](https://www.libsdl.org/download-1.2.php)

Download SDL-1.2.15.dmg

![sdl](https://i.ibb.co/hLmrnNS/Capture-d-cran-2020-08-13-17-15-33.png)

## Install SDL

Open file and make new SDL file. Copy paste SDL.framework and put file devel-lite into SDL file that you created

![](https://i.ibb.co/9470xZv/Capture-d-cran-2020-08-13-17-18-33.png)

Open Xcode, make a new C projet, drag and drop SDL.framework under Products file.
Layer the following boxes 

![](https://i.ibb.co/1RkXh56/Capture-d-cran-2020-08-13-17-26-16.png)

Now into "devel-lite" file take SDLMain.h and SDLMain.m,  drag and drop under Product. Same handling as before

![](https://i.ibb.co/8jP8PwW/Capture-d-e-cran-2020-08-14-a-08-19-24.png)

Add library cocoa.framework and foundation.framwork, click on the + into Link Binary with Librairies. 

![](https://i.ibb.co/5s8G0D4/Capture-d-e-cran-2020-08-14-a-08-37-08.png)

Into main.c change Default S source by Objective-C Source

![](https://i.ibb.co/RNNRcjf/Capture-d-e-cran-2020-08-14-a-08-38-21.png)

Into SDLMain.h adds /SDL 

![](https://i.ibb.co/7NvHF5h/Capture-d-e-cran-2020-08-14-a-08-39-33.png)

We're interested in the Runtime Binaries game. We download SDL2-2.0.5.dmg. Your Mac must have an Intel processor and not a PowerPC. To know your architecture go to apple , then "About this Mac". On the processor line. 

![](https://i.ibb.co/q5SNYSG/Capture-d-e-cran-2020-08-14-a-08-43-29.png)

Once downloaded, double click on it, it should open by itself without any problem. We find, SDL2.framework. 

![](https://i.ibb.co/Rc7Svjg/Capture-d-e-cran-2020-08-14-a-08-44-29.png)

Go to Finder, in devices, Macintosh or MacBook or iMac depending on the name of your device. Go into your disc, Macintosh HD. Then into the "library" document. Open the " Frameworks " file and make a copy and paste of SDL2.framework in this folder. 

![](https://i.ibb.co/m0k4zfK/Capture-d-e-cran-2020-08-14-a-08-50-26.png)

Now open Xcode, Create a new Xcode project, Command Line Tool (we're not going to look at Cocoa Application for C, but for Objective-c or swift, yes, but we'll see that later)  
 
If we add the library, i.e. #include <SDL2/SDL.h>, Xcode reports an error, normal because the library is not yet added to Xcode. 

![](https://i.ibb.co/hWpZRmH/Capture-d-e-cran-2020-08-14-a-08-52-13.png)

Then click on the project, Build Phases, Link Binary With Librairies (0 item), click on the +. Add Other, and look for the SDL2.framework library, which you can place in the Frameworks folder.  

![](https://i.ibb.co/hcPF7Xs/Capture-d-e-cran-2020-08-14-a-08-53-06.png)

Check in Build Setting that you have added the library, to do this type in the search bar "search framework". 

![](https://i.ibb.co/r6HyW0z/Capture-d-e-cran-2020-08-14-a-08-54-45.png)

If you miss "/Librairy/Frameworks" enter it manually, but on recent versions of Xcode you won't have this problem. 

Fix the bug in the terminal : 

![](https://i.ibb.co/s6xyFYN/Capture-d-e-cran-2020-08-14-a-08-57-07.png)

Now it's work :) 





