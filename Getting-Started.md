

## Requirements
Ant - [Download Page](http://ant.apache.org/bindownload.cgi)
Java JDK - [Download Page](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
OpenAL - [Windows Download Page](http://connect.creativelabs.com/openal/Downloads/oalinst.zip)

If you are a Linux user these should be available in your distributions package manager. Windows users will need to install the packages manually.

## Compiling
By default the program uses the Ant build system for compiling Mallet Engine. This tutorial will discuss how to compile Mallet Engine using a Command Line Interface. However, you can easily use your preferred IDE to do the job.

To compile the Mallet Engine, open your preferred terminal program and change directory till it reaches the Mallet Engine folder. On Linux & Mac, you can simple call the _compile.sh_ script. This script will clean the previous build and begin recompiling.

`./compile.sh`

For windows users, you'll need to do this manually at the moment, using the commands:

`ant clean
ant -f Build.xml`


