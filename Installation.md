
To get you up and running you'll need a BeagleBone Black embedded development board, an MPU9250 9DOF sensor and the software to connect it all.

Assuming you followed the [beaglebone.org Getting Started guide](http://beagleboard.org/getting-started) 
and have a working BeagleBone Black, you can SSH into it as root and we can move on to installing the software.

## Installation

Installation is straight forward and everything is handled for you in the
package. 

First things first, its a good idea to have all the tools needed
to install the package on your BeagleBone system.

While SSH-ed into your BBB on Debian or Ubuntu run (as root):

    apt-get update && apt-get install python-serial python-setuptools python-dev python-smbus python-pip

Clone the GitHub repository to get all the latest developments:

    git clone git@github.com:nvisnjic/BeagleSat.git

Once finished change to the python subfolder, for testing and install the
package

    cd python
    python setup.py install # Will install PyBBIO and NumPy if missing
    

Finishing the install without, errors your all set to start 
[connecting your hardware](Connecting-Hardware).

BeagleSat uses the PyBBIO library for interfacing with input-output 
devices and it will install it as a dependency if it's missing from your
BeagleBone. In case you want a newer version of PyBBIO, you can uninstall the pip version with:

    pip uninstall PyBBIO

and head on over to [the PyBBIO Installation
wiki](https://github.com/graycatlabs/PyBBIO/wiki/Installing-PyBBIO), for a
detailed guide.

## Uninstalling

If you want to remove your beaglesat install, similarly run:

    pip uninstall beaglesat

But you'll probably want to [test it first](#testing).


