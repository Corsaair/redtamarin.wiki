> **Disclaimer**  
> The Redtamarin project is not fully documented  
> the API are not complete but are in general stable


Getting Started
---------------

[What is Redtamarin?](Redtamarin)  
The one page that explains it all.

[Supported Operating System](SupportedOperatingSystem)  
The gory details of supporting a runtime for multiple platform.

[Compiling Programs](CompilingPrograms)  
How to compile ActionScript 3.0 programs for Redtamarin.

[Install the Redtamarin SDK](InstallRedtamarinSDK)  
How to install, setup and configure the Redtamarin SDK.

[Organise a Redtamarin Project](OrganiseRedtamarinProject)  
How to organise a Redtamarin project.


Programming Generalities
------------------------

[Application Programming Interface](API)  
Essential read about the Redtamarin API

[Libraries](Libraries)  
An overview of all the Redtamarin libraries  
embedded, external and hybrid

[Features and Limitations](FeaturesAndLimitations)  
All the Pros and Cons of using such thing as Redtamarin 


For Contributors
----------------

Redtamarin is a huge beast to tame, if you plan to contribute please read
[How To Contribute](HowToContribute).

If you plan to write documentation,  
some basic rules:
  - All ActionScript 3.0 source code documentation is done with **asdoc**.
    - [General asdoc informations](General-asdoc-informations)
    - [specific asdoc for Redtamarin](specific-asdoc-for-Redtamarin)
  - All the rest is done in **markdown**.
  - Each time a binary release is produced  
    ~~the documentation is published on http://docs.redtamarin.com/~~  
    this is temporarily disabled, please use the HTML documentation  
    provided in the SDK eg. `/usr/share/doc/redtamarin`  
    `$ open /usr/share/doc/redtamarin/api/index.html`  
    `$ open /usr/share/doc/redbean/api/index.html`  

If you plan to compile Redtamarin from sources.  
Everything you have to install and setup to be able to compile Redtamarin (the C/C++ source code)
  - under [Windows 8.1 pro](WindowsSetup)
  - under [Mac OS X 10.10 Yosemite](MacOSXSetup)
  - under macOS 10.12 Sierra **TODO**  
  - under [Linux Ubuntu 15.10 Wily Werewolf](LinuxUbuntuSetup)
  - optional:  
    the [Hardware Setup](HardwareSetup) of our own testing rig

[Compiling Redtamarin](CompilingRedtamarin)  
How to build, compile and test Redtamarin shell executable.