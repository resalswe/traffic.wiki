## Environment Set-up
### Prerequisite
The required libraries for this project are:

1. [Omnet++](http://www.omnetpp.org/documentation): Install instructions can be found under the documentation header. This page also contains introduction, tutorials, etc.
2. [MiXiM](http://mixim.sourceforge.net): This library of simulations models are also available in the 3rdParty directory in our git project. Installation instruction are explained below.

### Set-up
Below follows a step by step guide how to obtain, configure and build the sources.

- Obtain the source code from our github project and download the sources to arbitrarily directory.<br>
    **dir:$>** *git clone https://github.com/resalswe/traffic.git -b develop*

#### WSN simulation

1. Open the omnet++ IDE from the terminal.<br>
    **$>** *omnepp*
2. Select the workspace directory to where the cloned git source code is located.
3. In the omen IDE a question to import omnet++ examples and the *Inet* extension is ask. None of these are required.
4. Next we need to import MiXiM.
    * From the *File* menu choose menu item *Import*.
    * From the alternatives shown select *Existing Project into workspace*.
    * An import window is shown. In this window select archive file and browse to the *3rdParty* directory in the source repository and select MiXiM-2.3.zip.
    * Then select *Finish*
5. Next step is to import WSN.
    * From the *File* menu choose menu item *Import*.
    * From the alternatives show select *Existing Project into workspace*.
    * An import window is shown. In this window select root directory browse and select the root directory of the git source code.
    * In the options segment uncomment *Copy projects into workspace*
    * In the projects segment check the wsn project.
    * Then select *Finish*.
6. Import Project Set **[Optional]**
    * From the *File* menu choose menu item *Import*.
    * From the alternatives show select *Team Project Set*.
    * An team project set window is shown: In this window select file and browse *conf* directory in the source repository and select the file *wsn.psf*.
    * Then select *Finish*.