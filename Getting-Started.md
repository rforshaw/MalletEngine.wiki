## Introduction
The Mallet Engine provides an effective framework to allow developers to build their game with relative ease. Allowing them to focus on the game creation rather than managing resources and controlling events.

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

./TestProject/
./TestProject/src/
./TestProject/lib/
./TestProject/build/
