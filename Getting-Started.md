# Introduction
The Mallet Engine is designed to be a flexible framework, providing an abstract layer from the underlying technologies used. Allowing the Mallet Engine to take advantage of a wide range of different libraries and platform features, while still providing a consistent interface for developers to design and build their games to.

This tutorial aims to show you how to compile the Mallet Engine and introduce you to creating your own game project.

## Requirements
Ant - [Download Page](http://ant.apache.org/bindownload.cgi)
Java JDK - [Download Page](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
OpenAL - [Windows Download Page](http://connect.creativelabs.com/openal/Downloads/oalinst.zip)

If you are a Linux user these should be available in your distributions package manager. Windows users will need to install the packages manually.

## Compiling
By default the program uses the Ant build system for compiling Mallet Engine. This tutorial will discuss how to compile Mallet Engine using a Command Line Interface. However, you can easily use your preferred IDE to do the job.

To compile the Mallet Engine, open your preferred terminal program and change directory till it reaches the Mallet Engine folder. On Linux & Mac, you can simple call the _compile.sh_ script. This script will clean the previous build and begin recompiling.

`./compile.sh`

For windows users, you'll need to do this manually, using:

`ant clean`

`ant -f Build.xml`

The compiled version of the Mallet Engine will be situated in the _./build/jar_ folder.

## Running
Before we can run the Mallet Engine example, you will need to copy the _jar_ directory in _./lib_ to _./build/jar/_ resulting in the final directory structure _./build/jar/jar_.

This jar contains the JogAmp libraries used by Mallet Engine for OpenAL & OpenGL support.

On Linux and Mac machines call `./run` from the command line. A `run.bat` has been provided for Windows. Upon running you should be greeted with a black window, with a Moomba in the middle.

![Running the Mallet Engine example.](http://s1.postimg.org/qhkw131zz/snap1.png)

## Creating your own Project
Creating your own project is a relatively simple process, however it can be quite tedious and error prone. Hopefully with later versions, we will automate the process with a script.

### Setting up the folders
./TestProject/
>>> ./TestProject/compile.sh
>>> ./TestProject/Build.xml
>>> ./TestProject/src/
>>> ./TestProject/lib/
>>> >>> ./TestProject/lib/MalletEngine.jar
>>> ./TestProject/build/
>>> >>> ./TestProject/build/jar
>>> >>> >>> ./TestProject/build/jar/base
>>> >>> >>> ./TestProject/build/jar/jar
>>> >>> >>> ./TestProject/build/jar/MalletEngine.jar
>>> >>> >>> ./TestProject/build/jar/run
>>> >>> >>> ./TestProject/build/jar/run.bat


Create a new folder called _TestProject_.
Within _TestProject_ create _src_, _lib_, and _build_ directories.
Within _build_ create a _jar_ directory.
Copy the _compile.sh_, and _Build.xml_ from Mallet Engine to the _TestProject_ folder.
Copy the _MalletEngine.jar_ from Mallet Engine to the _lib_ folder.
Copy the _run_, _run.bat_, _MalletEngine.jar_, & _base_ from Mallet Engine to the _./build/jar_ folder.
Copy the _jar_ folder in _lib_ from Mallet Engine to _./build/jar_

Once completed you'll need to open the _Build.xml_ in your favourite text editor.

`<project name="Mallet-Engine" basedir="." default="clean-build">` to `<project name="Test-Project" basedir="." default="clean-build">`

`<property name="MALLETENGINE"	value="MalletEngine"/>` to `<property name="MALLETENGINE"	value="TestProject"/>`

### Creating an Entry Point
In the src folder create a new directory called _com_, within _com_ create _test_ folder, and finally within _test_ create a _main_ folder.

Copy the Main.java from the Mallet Engine > _./src/com/linxonline/mallet/main/Main.java_ and place it at the end of the file structure we just created.

Open _Main.java_ in TestProject and rename the top line: `package com.linxonline.mallet.main ;`
 to `package com.test.main.Main ;`

### Running the new Project
On Linux and Mac you will want to open the _run_ file located in ./build/jar folder, and edit the last line, replace com.linxonline.mallet.main.Main with the package location of the new entry point: com.test.main.Main

For Windows you will want to open the _run_ file located in _./build/jar_ folder, and edit the last line, replace _com.linxonline.mallet.main.Main_ with the package location of the new entry point: _com.test.main.Main_

Once the project has been compiled a new jar will appear in the _./build/jar/_ directory. As you did when compiling the Mallet Engine to run the Test Project simply execute the needed _run_ or _run.bat_ for your platform.