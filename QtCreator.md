# Qt Creator Setup
## How To Configure Qt Creator to work on the project

### Prepare the kit for the project

Open *Qt Creator*

Once Opened go to the tools menu on the top of the screen:

[[https://github.com/FanatikDevelopment/CXX2dGames/raw/master/resources/qt_tuto_1.png|alt=Qt creator main screen]]

Then select *Options...*, a dialog box will appear:

[[https://github.com/FanatikDevelopment/CXX2dGames/raw/master/resources/qt_tuto_2.png|alt=Qt option dialog"]]

On the left side of the dialog, select *Kits* and select the *Kits* tab in the right part.

Then select your default kit and click *clone*.

[[https://github.com/FanatikDevelopment/CXX2dGames/raw/master/resources/qt_tuto_4.png|alt=Qt configure kit"]]

Afterward you can select the new kit and rename it *Clang 12* or whatever name you want to give it
and select the **Compiler** for **C** and **C++**.
Please select the Clang-12 for 64 bits compiler for each language.

[[https://github.com/FanatikDevelopment/CXX2dGames/raw/master/resources/qt_tuto_5.png|alt=Qt select compiler"]]

> You can optionally set this kit as the default kit for *Qt Creator*

Now go to the *C++* section on the left panel of the dialog. Select the *File Namming* tab and uncheck the *File name in lower case* checkbox.

[[https://github.com/FanatikDevelopment/CXX2dGames/raw/master/resources/qt_tuto_3.png|alt=Qt configure file naming"]]

Now the editor is configured you can open the project.

To do so, open the *CMakeList.txt* file in the project root directory.

[[https://github.com/FanatikDevelopment/CXX2dGames/raw/master/resources/qt_tuto_6.png|alt=Qt open project"]]

*Qt Creator* will then ask you to configure the project.

Unselect the default kit if it is not the one you've just created. Then select the clang 12 kit. You can uncheck the boxes related to the build type for *Release*, *Release With Debug Information* and *Release With Minimum Size* or keep it checked but change the *build* directory location to point in a build directory inside the project root directory for each build type you decide to include.

[[https://github.com/FanatikDevelopment/CXX2dGames/raw/master/resources/qt_tuto_7.png|alt=Qt configure project"]]

Finally you need to go to help in the far right menu of the main window of *Qt Creator* and click *about plugins*, Clang Format might be unchecked, please check it and restart *Qt Creator*

[[https://github.com/FanatikDevelopment/CXX2dGames/raw/master/resources/qt_tuto_8.png|alt=Qt add clang format"]]

Now you are ready to work on the project.