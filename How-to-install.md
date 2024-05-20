**sinT** can be installed in various ways, depending on your interests and the characteristics of your system:
* **Standard standalone application**
* **Kiosk mode standalone application**, aimed at running in full screen on systems based entirely on sinT
* **VST3** plugin, integrable into the workflow of the most popular DAWs along with other plugins.

In order to easily install sinT in any of its flavors, installers/packages are provided for the following systems:
* **Windows (x64)**
* **Linux (Debian-based) distros (x64)**
* **Raspberry Pi OS (ARM)**

If your system is not listed above but supports **JUCE 7** (the framework version on which sinT is based), you can package your [own build of sinT](PONER ENLACE A .2).

## 1. Installation media provided by sinT
### 1.1 Windows
To install sinT on a x64 Windows computer, you can download and run the [installer](https://github.com/AlbertoNR98/sinT-Tools/tree/master/Installers/Windows) created with InnoSetup.

### 1.2. Linux (Debian-based)
#### 1.2.1. x64
Installers are offered for x64 systems with Debian-based distros such as Ubuntu, since they are the most popular currently. However, JUCE and, therefore, sinT, are compatible with any Linux distribution, so it will be possible to create your own installer (ENLACE A .2) in case you use another type of distro.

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

## 2. Compile your own sinT version
If your system supports JUCE 7 and you want to compile your own version, either with the original code or with some modification, or create an installer for your system, you can do so by following the following steps:

### 2.1. Download JUCE and Projucer
First of all, you must download the JUCE 7 source code from its [official repository](https://github.com/juce-framework/JUCE/releases). After this, run the **Projucer** project manager.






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