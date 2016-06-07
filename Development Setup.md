# Development Setup

For development it is recommended to build [OpenWalnut from source](http://www.openwalnut.org/projects/openwalnut/wiki/Getting_OpenWalnut#Source-Installation) and use this setup for the NA-Online toolbox. Furthermore, a developer should read:

* [OpenWalnut Documentation](http://www.openwalnut.org/projects/openwalnut/wiki/Documentation)
* [OpenWalnut Coding Standard](http://www.openwalnut.org/projects/openwalnut/wiki/CodingStandard)
* [OpenWalnut Developer Guidelines](http://www.openwalnut.org/projects/openwalnut/wiki/DeveloperGuidelines)

After this boring duty, you have to download and install the 3rd party libraries (*na-online_dependencies*), see [Download & Installation](Download%20%26%20Installation). To permanently point CMake to the correct library paths, you have to:

1. setup the environment variables (recommended), or
2. move them to ``/opt/include`` and ``/opt/lib``.


## Environment Variables
---

* Help on [Ubuntu Documentation](https://help.ubuntu.com/community/EnvironmentVariables)
* **Session-wide** (single user) - edit one of these files:
    - ``~/.pam_environment``, syntax ``VAR_NAME=VALUE``,
    - ``~/.profile``, syntax ``export VAR_NAME=VALUE``, or
    - ``~/.bashrc``, syntax ``export VAR_NAME=VALUE``
* **System-wide** (multi user) - edit one of these files:
    - ``/etc/environment``, syntax ``VAR_NAME=VALUE``, or
    - ``/etc/profile.d/*.sh``, syntax ``export VAR_NAME=VALUE``
* Point CMake to OpenWalnut:

        OPENWALNUT_INCLUDEDIR=<path to OpenWalnut>/src
        OPENWALNUT_LIBDIR=<path to OpenWalnut>/build/lib

* Point CMake to the 3rd party libraries

        MNE_INCLUDE_DIR=~/na-online_dependencies/mne-cpp/MNE
        MNE_LIBRARY_DIR=~/na-online_dependencies/mne-cpp/lib
        FTB_BUFFER_INCLUDE_DIR=~/na-online_dependencies/fieldtrip/realtime/src/buffer/src
        FTB_BUFFER_LIBRARY=~/na-online_dependencies/fieldtrip/realtime/src/buffer/src/libFtbBuffer.a
        FTB_CLIENT_INCLUDE_DIR=~/na-online_dependencies/fieldtrip/realtime/src/buffer/cpp
        FTB_CLIENT_LIBRARY=~/na-online_dependencies/fieldtrip/realtime/src/buffer/cpp/libFtbClient.a


## Setup Eclipse CDT
---

1. Download latest *Eclipse IDE for C/C++ Developers*: [eclipse.org/downloads](http://eclipse.org/downloads)
2. It is recommended to increase memory for JVM
    - modify ``eclipse.ini``
    - change e.g. ``-Xmx384m`` to ``-Xmx1024m`` or more
3. Clone/Copy OpenWalnut and NA-Online to ``~/workspace_nao``, e.g.:
    - ``~/workspace_nao/OpenWalnut``
    - ``~/workspace_nao/na-online_ow-toolbox``
4. Start Eclipse with the workspace ``~/workspace_nao``
5. Create a project for OpenWalnut:
    - _File/New C++ Project_
    - _Makefile project/: Empty Project; Toolchain: Linux GCC; Project Name: OpenWalnut_
    - Use the folder of your cloned OpenWalnut as project name. There should be a warning, ignore it.
6. Create a project for NA-Online:
    - _File/New C++ Project_
    - _Makefile project/: Empty Project; Toolchain: Linux GCC; Project Name: na-online_ow-toolbox_
    - Use the folder of your cloned NA-Online as project name. There should be a warning, ignore it.
7. Setup includes and symbols for Auto Completion, Highlighting and more
    - Right click on NA-Online project or OpenWalnut project
    - Open _Properties/C++ General/Path and Symbols_
    - Setup missing Includes (_na-online_dependencies_), Source Location, ...
8. Setup Code Style for Auto Formatter
    - Open _Windows/Preferences_
    - _C/C++/Code Style/Formatter_
    - _Import_ ``~/workspace_nao/na-online_ow-toolbox/tools/style/codeStyleDefinition_OpenWalnut_eclipse.xml``
    - Setup in specific projects: _OpenWalnut_ and _na-online_ow-toolbox_
9. Setup Code Templates for C++ source and header files
    - Open _Windows/Preferences_
    - _C/C++/Code Templates_
    - _Import_ ``~/workspace_nao/na-online_ow-toolbox/tools/style/codeTemplate_cpp_NA-Online_eclipse.xml`` to _Files/C++ Source File_
    - _Import_ ``~/workspace_nao/na-online_ow-toolbox/tools/style/codeTemplate_hpp_NA-Online_eclipse.xml`` to _Files/C++ Header File_
    - You can now select the Code Template when creating a C++ source or header file
    - For classes do:
        - NOTE: Unfortunately this is not  project specific!
        - Backup the _Default C++ source/header template_  
        - Copy the patterns of NA-Online to _Default C++ source/header template_


## Setup Mercurial (hg)
---

Set your name and e-mail for commits.
Use your global hg settings in ``~/.hgrc`` or repository settings in ``~/workspace_nao/na-online_ow-toolbox/.hgrc``:

        [ui]
        username = forename surname <mail@example.com>
        # Optional: Set your favorite tools
        editor = nano
        merge = meld