# Welcome to the Viper-Browser wiki!


I forked this project in order to see if I can convert it to using tabs,
for things like the Download and Bookmark Manager.

I want to get this Application working on AppVeyor so it can deploy Linux, Windows, and Mac executables.

## AppVeyor Issues

I am having issues with QtWebEngine and Deploy Linux, 
I made the build script use either deploylinux or deploylinuxqt.

## AppVeyor Script

I have a GitHub Project called QtAppVeyor, it is here https://github.com/Light-Wizzard/QtAppVeyor,
this is the script I use from it,
this script allows any project to use it with just a few variables to fill in.


```
for:
-
  matrix:
    only:
      - image: Ubuntu2004 # Windows or MacOs
  environment:
    MY_BIN_PRO_RES_NAME: WeBookBrowser
    MY_QIF_PACKAGE_URI: packages/com.lightwizzard.webookbrowser/data
    MY_OS: Ubuntu
    MY_COMPILER: Qt
    MY_MAKE: cmake # cmake or qmake
    MY_MAKE_MAJOR: v3.13
    MY_MAKE_MINOR: 3.13.5
    MY_ZSYNC_UPDATE: false
    MY_QT_VERSION: 6.2.1
    MY_VS_VERSION: 2019
    MY_QT_IF_VERSION: 4.1.1
    MY_PYTHON_VER: 3.9
    MY_PYTHON_REQUIRED: true
    MY_UPGRADE_OS: false # apt-get upgrade: true or false only
    RUNTIME_LINKAGE: static
    COVERITY_BUILD_CANDIDATE: True
  install:
    # Create our AppVeyor version
    - ps: $env:REPO_NAME =  $env:APPVEYOR_REPO_NAME.Substring($env:APPVEYOR_REPO_NAME.IndexOf('/') + 1)
    - ps: $env:package_version = ("$(git describe --tags --always --long)").trim()
    - ps: Update-AppveyorBuild -Version "$env:package_version-$env:APPVEYOR_BUILD_NUMBER"
    - git submodule update --init --recursive
    - sh: bash -c 'scripts/install.sh'
  build_script:
    - sh: bash -c 'scripts/build_script.sh'
  artifacts:
    - path: '*.zip'
      name: 'ZipInstaller'
```

Note the key fields that are used in the build script:

- MY_BIN_PRO_RES_NAME: WeBookBrowser
- MY_QIF_PACKAGE_URI: packages/com.lightwizzard.webookbrowser/data
- MY_OS: Ubuntu # Windows or MacOs
- MY_COMPILER: Qt
- MY_MAKE: cmake # cmake or qmake
- MY_MAKE_MAJOR: v3.13
- MY_MAKE_MINOR: 3.13.5
- MY_ZSYNC_UPDATE: false
- MY_QT_VERSION: 6.2.1
- MY_VS_VERSION: 2019
- MY_QT_IF_VERSION: 4.1.1
- MY_PYTHON_VER: 3.8 # Last version Windows 7 can run
- MY_PYTHON_REQUIRED: true # true of false
- MY_UPGRADE_OS: false # apt-get upgrade: true or false only

## Folder layout for Linux Deploy Qt

If you use Linux Deploy Qt, you want to store your .desktop installer file under share applications,
in the build script, it uses the variable ${MY_BIN_PRO_RES_NAME}.desktop, and store another copy under data,
in case you use Linux Deploy.

If you have Libraries you need to deploy put them in lib:


```
└── usr
    ├── bin
    │   └── your_app
    ├── lib
    └── share
        ├── applications
        │   └── your_app.desktop
        └── icons
            └── hicolor
                └── 256x256 
                    └── apps 
                        └── your_app.png

```
## shellcheck

I run shellcheck to ensure that the syntax is right, and why you will find a lot of extra code like a semicolon; to end all lines that should have a termination.

shellcheck -x scripts/build_script.sh

### End of File