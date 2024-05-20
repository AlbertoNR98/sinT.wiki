**sinT** can be installed in various ways, depending on your interests and the characteristics of your system:
* **Standard standalone application**
* **Kiosk mode standalone application**, aimed at running in full screen on systems based entirely on sinT
* **VST3** plugin, integrable into the workflow of the most popular DAWs along with other plugins.

In order to easily install sinT in any of its flavors, installers/packages are provided for the following systems:
* **Windows (x64)**
* **Linux (Debian-based) distros (x64)**
* **Raspberry Pi OS (ARM)**

If your system is not listed above but supports **JUCE 7** (the framework version on which sinT is based), you can package your [own build of sinT](https://github.com/AlbertoNR98/sinT/wiki/How-to-install#2-build-your-own-sint-version).

## 1. Installation media provided by sinT
### 1.1 Windows
To install sinT on a x64 Windows computer, you can download and run the [installer](https://github.com/AlbertoNR98/sinT-Tools/tree/master/Installers/Windows) created with InnoSetup.

### 1.2. Linux (Debian-based)
#### 1.2.1. x64
Installers are offered for x64 systems with Debian-based distros such as Ubuntu, since they are the most popular currently. However, JUCE and, therefore, sinT, are compatible with any Linux distribution, so it will be possible to create your [own installer] (https://github.com/AlbertoNR98/sinT/wiki/How-to-install#2-compile-your-own-sint-version) in case you use another type of distro.

For Debian-based x64 systems, two .deb packages are offered for ARM systems such as the Raspberry Pi:
* `sint-digital-synth_1.1.1_Linux_x64.deb` -> Install the standard standalone version (**sint-digital-synth** package) and load both the factory presets and the VST3 plugin into the system.
* `sint-digital-synth-kiosk_1.1.1_Linux_x64.deb` -> Installs the standalone version prepared to run in kiosk mode (**sint-digital-synth-kiosk** package), in addition to loading the factory presets into the system.

To install the selected package, tools such as apt can be used:
```
sudo apt install 'package path' #e.g. sudo apt install '~/Desktop/sint-digital-synth_1.1.1_Linux_x64.deb'
```
In it, you can select both the installation paths and the components that will be part of it. Additionally, it will load the factory presets into the system.

#### 1.2.2. Raspberry Pi OS (ARM)
As with Debian-based distros for x64 systems, two .deb packages are offered for ARM systems such as the Raspberry Pi:
* `sint-digital-synth_1.1.1_Linux_RPi.deb` -> Install the standard standalone version (**sint-digital-synth** package) and load both the factory presets and the plugin in VST3 format into the system.
* `sint-digital-synth-kiosk_1.1.1_Linux_RPi.deb` -> Installs the standalone version prepared to run in kiosk mode (**sint-digital-synth-kiosk** package), in addition to loading the factory presets into the system.

To install the selected package, tools such as apt can be used:
```
sudo apt install 'package path' #e.g. sudo apt install '~/Desktop/sint-digital-synth_1.1.1_Linux_RPi.deb'
```
After completing the installation, a shortcut will appear within the Raspberry Pi OS menu, in the **_Sound & Video_** category.

### 1.3. MacOS (coming soon)
sinT does not offer an installer for Mac basically because, at this moment, I (AlbertoNR98, the creator and, at the moment, only member of the sinT developer community) do not have a Mac computer for development.

If you have a Mac computer and want to create an installer following the linked official JUCE [tutorial](https://docs.juce.com/master/tutorial_app_plugin_packaging.html#tutorial_app_plugin_packaging_installers_mac), **your contribution will be appreciated :)**

## 2. Build your own sinT version
If your system supports JUCE 7 and you want to compile your own version, either with the original code or with some modification, or create an installer for your system, you can do so by following the following steps:

### 2.1. Download JUCE and Projucer
First of all, you must download the JUCE 7 source code from its [official repository](https://github.com/juce-framework/JUCE/releases). After this, run the **Projucer** project manager.

### 2.2. Download sinT source code
To compile your own version of sinT, the sinT [source code](https://github.com/AlbertoNR98/sinT) must be downloaded logically. If you do not want to modify the code, it is recommended to download the `master` branch. In any other case, it is recommended to read the [_How to contribute_](https://github.com/AlbertoNR98/sinT/wiki/How-to-contribute) section of this wiki.

### 2.3. Add or use an Exporter to the sinT Projucer project
From Projucer, you must open the file **_sinT.jucer_**, downloaded in the previous step. Within this project, we will have _Exporters_, which are export mechanisms for sinT. 
In the _Exporters_ section, by default you can find export configurations for Windows (Visual Studio 2022) and for Linux (Makefile).

Within each Exporter, we see 4 configurations.
* `Debug`: Compiles the standard standalone version and the VST3 plugin in debug mode.
* `Release`: Compiles the standard standalone version and the VST3 plugin in release mode.
* `Debug_Kiosk`: Compiles sinT Kiosk mode standalone and the VST3 plugin in debug mode.
* `Release_Kiosk`: Compiles sinT Kiosk mode standalone and the VST3 plugin in release mode.

To get the full performance of sinT, it will need to be compiled using the `Release` and `Release_Kiosk` configurations, leaving the other configurations for development tasks.

If you use an IDE-based Exporter, you will be able to select these settings using its graphical interface. If, on the other hand, you use the Linux Makefile, you must execute:
```
make CONFIG=Release # release mode
make CONFIG=Release_Kiosk # release Kiosk mode
```

**IMPORTANT**: In previous versions of sinT, the `Debug_Kiosk` and `Release_Kiosk` settings included flags that prevented compilation of the VST3 format because it does not make sense on a Kiosk-type system. However, as of JUCE 7.0.6, the project structure for generating VST3s has changed, making this flag no longer work. Therefore, even if VST3 is compiled in Kiosk format, it is recommended not to use it to avoid compatibility problems with DAWs and conflicts with audio drivers.

### 2.4. Create an installer (optional)
If you want, you can create an installer or package that is compatible with your system and makes it easier to distribute sinT. To do this, you can use the resources uploaded in the [sinT-Tools repository](https://github.com/AlbertoNR98/sinT-Tools) or use your own methods.

In any case, respect the paths of each file (accessible in the InnoSetup script for Windows or by unzipping the .deb package for Linux) that is part of the sinT installation to avoid performance problems.

### 2.5. Contribute to sinT project
If you think your build could be interesting to other people or you have created a new module, you can use [_Discussions' Show ant tell_](https://github.com/AlbertoNR98/sinT/discussions/categories/show-and-tell) to teach it or contribute to the project. In the latter case, you must follow the rules set out in the wiki, in the section [**_How to contribute_**](https://github.com/AlbertoNR98/sinT/wiki/How-to-contribute)

## 3. Troubleshooting
### 3.1. Windows installer detected as Trojan
It is possible that when you download JUCE, your antivirus may mistakenly detect the installer as a Trojan. This is because the installer (created with InnoSetup and whose code can be ckecked in the [sinT-Tools](https://github.com/AlbertoNR98/sinT-Tools/tree/master/Installers/Windows) repo), is not digitally signed by one.

In this case, it is recommended to update the Windows Defender security definitions, since it is in the list of security definitions after being analyzed by Microsoft personnel, who confirmed that it is not malicious software.

### 3.2. Error installing .deb package on Linux
This error is likely due to the fact that predependencies cannot be satisfied. sinT uses the `menu` package to be able to add a shortcut. To install it:
```
sudo apt update && sudo apt upgrade
sudo apt install menu
```