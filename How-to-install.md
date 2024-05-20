**sinT** can be installed in various ways, depending on your interests and the characteristics of your system:
* **Standard standalone application**
* **Kiosk mode standalone application**, aimed at running in full screen on systems based entirely on sinT
* **VST3** plugin, integrable into the workflow of the most popular DAWs along with other plugins.

In order to easily install sinT in any of its flavors, installers/packages are provided for the following systems:
* Windows (x64)
* Linux (Debian-based) distros (x64)
* Raspberry Pi OS (ARM)

If your system is not listed above but supports **JUCE 7** (the framework version on which sinT is based), you can package your own build of sinT (PONER ENLACE A .2).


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

If you have a Mac computer and want to create an installer following the linked official JUCE [tutorial](https://docs.juce.com/master/tutorial_app_plugin_packaging.html#tutorial_app_plugin_packaging_installers_mac), your contribution will be appreciated :)
