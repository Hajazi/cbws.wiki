# Running Message
Example how to create running message with SFML 2.x using Codeblocks IDE.

1.Install Codeblocks & SFML
-------------------------
Download and install Codeblocks:
   

http://prdownload.berlios.de/codeblocks/codeblocks-13.12mingw-setup-TDM-GCC-481.exe

Install into 
your local driver like this 'C:\CodeBlocks'.
   Select 'GNU GCC Compiler' as your default compiler.

-------------------------
Download and install SFML:
http://www.sfml-dev.org/files/SFML-2.2-

windows-gcc-4.8.1-tdm-32-bit.zip
Unzip into Codeblocks folder, something like this 'C:\CodeBlocks\SFML-2.2'.

2.Create new SFML project:
------------------------
From Codeblocks IDE, click 'Create 

New Project'.
From pop-up window, scroll down and select 'SFML Project' and click 'GO'.

Click 'Next', select 'SFML 2.0' and click 'Next'.

Select 'Dynamic Link Library' and click 'Next'.

------------------------
Project Title : RunText
Folder to create project in: <you decide>
Click 'Next'
------------------------
Please select SFML's location:
C:\CodeBlocks\SFML-2.2
Click 'Next'.
Click 'Finish'.

3.Setup Project Configuration:
----------------------------
We are going to run our project in 'Release' mode.
----------------------------
Change build target to 'Release'.
'Build' -> 'Select Target' -> 'Release'
Change project properties 'Release' mode 'Execution working dir:' from '.' to 'bin\Release\'.
'Project' -> 'Properties...'

----------------------------
From pop-up window:
Click tab 'Build Targets'
From panel 'Build Target'
Click on 'Release' item.
Change 'Execution working dir:' from '.' to 'bin\Release\'.
   
```cpp
#include <SFML/Graphics.hpp>

#define BOX_W       150     // width
#define BOX_H       120     // height
#define BOX_XY      10      // speed

#define FOOTER_H    70      // footer height

int main()
{
    // Get screen full size
    sf::VideoMode vm = sf::VideoMode::getDesktopMode();
    int SCR_W = vm.width;
    int SCR_H = vm.height;

    // Create the main window
    sf::RenderWindow app(sf::VideoMode(SCR_W, SCR_H), "SFML window", sf::Style::Fullscreen);
    //
    app.setFramerateLimit(50);
    app.setVerticalSyncEnabled(true);

```

