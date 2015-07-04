## Getting the Mallet Engine

If you are using _git_ you can pull the Mallet Engine repository with:

`git clone https://github.com/rforshaw/MalletEngine.git`

or [click here](https://github.com/rforshaw/MalletEngine/archive/master.zip) to download the zipped version.

## Requirements
* Ant - [Download Page](http://ant.apache.org/bindownload.cgi)
* Java JDK 6+ - [Download Page](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* OpenAL - [Windows Download Page](http://connect.creativelabs.com/openal/Downloads/oalinst.zip)
* JOGL - [Download Page](http://jogamp.org/deployment/jogamp-current/archive/jogamp-all-platforms.7z)
* JSON - [Download Page]()

If you are a Linux user these should be available in your distributions package manager. Windows users will need to install the packages manually.

### Compiling Mallet Engine

Like many Java based applications Mallet Engine uses the Ant Build System. This tutorial will discuss how to compile the Mallet Engine via the command line, there is currently no project files available for popular IDEs, you'll have to set that up yourself.


To compile the Mallet Engine navigate to the desktop directory within the Mallet Engine folder. 

To compile the Mallet Engine, open your preferred terminal program and change directory till it reaches the Mallet Engine folder. On Linux & Mac, you can simple call the _compile.sh_ script. This script will clean the previous build and begin recompiling.

    ./compile.sh

For windows users, you'll need to do this manually, using:

    ant clean

    ant -f Build.xml

The compiled version of the Mallet Engine will be situated in the _./build/jar_ folder.

### Running
Before we can run the Mallet Engine example, you will need to copy the _jar_ directory in _./lib_ to _./build/jar/_ resulting in the final directory structure _./build/jar/jar_.

This jar contains the JogAmp libraries used by Mallet Engine for OpenAL & OpenGL support.


To run the example-game for Linux and Mac call:

    ./run

For Windows users :    

    run.bat

Upon running you should be greeted with a Moomba. To see additional example code, check out _src/com/linxonline/mallet/main/Main.java_

![Running the Mallet Engine example.](http://s1.postimg.org/qhkw131zz/snap1.png)