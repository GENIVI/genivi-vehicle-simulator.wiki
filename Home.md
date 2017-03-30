# Overview
The project and the initial software code have been developed by Elements Design Group of San Francisco and the Jaguar Land Rover Open Software Technology Center in Portland, Oregon. The motivation was to provide an open source, extensible driving simulator project for the development community. While there are multiple potential uses for the application, the primary goal was to create an application to assist in the development and testing of IVI systems related to driver distraction.

## How was the simulator built?
The project was created with Unity 5.3.4 and runs on Windows 10 (64 bit). To download the Unity IDE, please click [here](https://unity3d.com/get-unity/download). Unity provides the ability to generate builds for Windows, Linux, and Mac OS X.
Note: there are multiple versions of Unity. Please familiarize yourself with their licensing requirements and download the version of unity which best applies to your organization. While Unity and Windows have proprietary licenses, all of the software code in the GVS project itself is open source licensed. Additionally, while there is a Beta version of the unity editor available on Linux, additional development would be required to create a functioning Linux project (has not been tested). 
 
## Who are the maintainers of the GVS project?

Daniel Schambach daniel@elementsgroup.com

James Bennett jbennet9@jaguarlandrover.com


## System Requirements
### Simulator PC
CPU – 5th Generation Core i7 GPU

GPU - Single GTX 980 Ti, GTX Titan, or Quadro K6000

RAM – 12 GB

Motherboard - ASUS X99 E WS

Operating System - Windows 10


### Instrument Cluster PC

CPU - Intel Core i5 or better

OS - Windows 10

GPU - Integrated Graphics are sufficient


## Getting Started
### Developers
The repository can be cloned [here](https://github.com/GENIVI/genivi-vehicle-simulator). However, if you plan on developing within the Unity Editor itself, it is recommended that you fork this repository and develop from within your fork. _Note, the project uses LFS, so users will need to enable LFS for Git._ It can be helpful to use [windows credential manager](https://blogs.msdn.microsoft.com/visualstudioalm/2015/12/08/announcing-the-git-credential-manager-for-windows-1-0/) to configure permissions, etc. 


### End Users
This project is in a very early stage of release. In the near future, End Users may download binaries of the application here (URL TK). Several builds will been created for various hardware configurations. They are:
One 1920 x 1080 Monitors
Two 1920 x 1080 Monitors (total resolution 3840x1080)
Three 1920 x 1080 Monitors (total resolution 5760x1080)