If you are an enthusiast of synthesizers, music in general, or have knowledge of developing audio applications or graphical interfaces, you can contribute to sinT.

In [Discussions](https://github.com/AlbertoNR98/sinT/discussions) tab, you can:
* Ask questions you're wondering about.
* Share ideas to improve the project.
* Engage with other community members.

If, in addition to this, you think you can improve the code of any of the software modules that make up sinT or create a new one, you **must** follow the following steps:


## 1. Know the philosophy of sinT
Before contributing to the project in code form, you should be clear about certain aspects of sinT:
* The main objective of sinT is compatibility with the largest number of devices possible, regardless of their power or characteristics. sinT should work in the same way on a desktop processor as it does on a mobile or "embedded" system such as a [Raspberry Pi](https://www.raspberrypi.com).
* The sinT graphical interface must respect this principle of compatibility, so small-inch and touch screens must be taken into account when developing its elements.
* The sinT software architecture is clearly differentiated into the signal processing section and the graphic section. Contributions must follow this scheme, the details of which can be seen in other contributions or commits of the project.
* sinT follows a strongly modular structure, so that each user who compiles their own version of sinT can only include the instances of the modules that they consider appropriate for their needs. New contributions must conform to this design pattern.


## 2. Download the development tools
### 2.1. JUCE
As stated on its [own website](https://juce.com), _JUCE is the most widely used framework for audio application and plug-in development. It is an open source C++ codebase that can be used to create standalone software on Windows, macOS, Linux, iOS and Android, as well as VST, VST3, AU, AUv3, AAX and LV2 plug-ins._

Among its main characteristics, which made it the basis on which sinT was developed, stand out the ease with which the same source code can be adapted to various platforms, architectures and formats, as well as the fluid integration and support between the dedicated functions to digital audio processing (DSP) and those aimed at the graphical interface section.

If you are not familiar with JUCE, you can access a multitude of [tutorials](https://juce.com/learn/tutorials/) and resources available both on its website and elsewhere on the internet.

The latest version of sinT (**1.1.1**) uses code from the JUCE framework (**version 7.0.12**).

**IMPORTANT:** If you are using a Debian-based system for development, make sure you have the [necessary dependencies](https://github.com/juce-framework/JUCE/blob/master/docs/Linux%20Dependencies.md) installed to build JUCE projects.

### 2.2. An IDE
It is recommended to use an IDE to facilitate the development and compilation of your code. The graphical tool **Projucer**, included in the JUCE download, allows you to create and manage projects (exporters) for today's most popular IDEs. Therefore, it is recommended to check which IDEs are compatible with Projucer and select the one that best suits your needs.

The development of sinT has been carried out, until version 1.1.1, in Visual Studio 2022.

### 2.3. Git, GitHub and Gitflow
* Make sure you have a [GitHub account](https://github.com/signup/free).
* Learning Git:
  * GitHub Help: [Good Resources for Learning Git and GitHub](https://help.github.com/articles/good-resources-for-learning-git-and-github/)
  * [Git Basics](https://git-scm.com/book/en/v2): install and getting started
* Learning Gitflow


## 3. Fork this repository
First of all, fork this repository by clicking on the `fork` button on the top of this page. This will create a copy of this repository in your account.


## 4. Clone the repository
Now clone the forked repository to your machine. Go to your GitHub account, open the forked repository, click on the `code` button and then click the `copy to clipboard` icon.

Open a terminal and run the following git command:
```bash
git clone "forked-repo-url"
```
By running this command, you are copying the contents of the repo you forked to your computer.


## 5. Create a branch
Change to the repository directory on your computer (if you are not already there):
```bash
cd sinT
```

Now create a branch based on **remote _develop_ branch** using the following command:
```bash
git switch -c new-branch develop    #git switch -c <new-branch> [<start-point>]
```

**IMPORTANT:** To contribute to sinT it will be necessary to follow the **Gitflow** branching workflow scheme. 

In previous contributions to version 1.1, this pattern was not followed because it was a personal academic project, so everything was done in _develop_ and later merged into _master_. However, in this new contributory stage of the project, all branches created must belong to one of the categories proposed by Gitflow (**_feature_ or _hotfix_**) and all change proposals must be made through [**Pull Requests**](#pull-requests).

An example of correct branch naming according to Gitflow:
```bash
git switch -c feature/new-feature develop
```


## 6. Setup Projucer and create an Exporter
By downloading JUCE on your system, you have also downloaded the Projucer tool, which will allow you to manage the source code files that you add/modify and create Exporters, which are projects compatible with your IDE to be able to program and compile your contributions.

First, log in to Projucer. Since sinT uses the GPLv3 license, you can use a JUCE account or click `Enable GPL mode`.

After this, open the `sinT.jucer` file, downloaded when cloning the repository in the previous step. In Projucer you will add source code files, activate the JUCE modules from which they inherit your contributions and create the exporter associated with your IDE.

From Projucer, once the Exporter is created, you can run your IDE and start programming!.


## 7. Make changes and commit them
After developing the code of your contribution, you must make a commit to integrate it into the previously created branch, accompanied by a descriptive message. This is done with the following command:
```bash
git commit -m "Descriptive commit message"
```

## 8. Push changes to remote GitHub repository
In order to update the remote repo with changes made to the local clone, you must push them with the following command:
```bash
git push -u origin your-branch-name    #e.g. git push -u origin feature/new-feature
```

<a id="pull-requests"></a>
## 9. Submit your changes for review
The last step when contributing code is to create a **Pull Request**. This is a GitHub mechanism that forces repository administrators to review changes before finally integrating them into the project.

If you go to your repository on GitHub, you'll see a `Compare & pull request` button. Click on that button.
Now submit the pull request.


This pull request will be reviewed and you will be notified if it has been merged into develop/main branch or if, instead, it needs some extra modification to be part of sinT
