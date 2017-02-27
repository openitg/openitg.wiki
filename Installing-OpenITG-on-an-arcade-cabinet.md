## Installing an OpenITG machine revision
To successfully install an OpenITG machine revision on an itg arcade cab you need to manually place at least one file on the arcade harddrive. The easiest way to do this is by booting a secondary linux OS from an USB thumbdrive.

### Gain access to the harddrive
There are many ways to do this and this guide tells one way: http://www.boxorroxors.net/tutorials.php?mode=view&t=195

### Copy files
1. When downloading an OpenITG machine revision it is always coupled with an rsa key named "Patch.rsa". Acquire such a key and put it on the thumbdrive.
2. Mount hda3 and copy Patch.rsa to it's root.
ITG will now be able to install machine revisions signed by the OpenITG team (or from whoever created your Patch.rsa file).

### Install machine revision
Install the machine revision like you would normally do through the in-game interface.

## Recovering from a boot loop
If OpenITG is unable to start for some reason the machine may get stuck in a boot loop. Fixing this requires manually restoring the system to it's previous state. There are a couple of options on how to do this.

### Apply a disk image
If you have prepared by backing up an image of the disk you can simply restore it.

### Manually extracting a machine revision
1. Boot the machine from a thumbdrive and mount hda3.
2. Create a new directory in the root named "new-patch". hda3 is mounted by the itg drive as /stats/ so what we want is the itg start-game.sh script (in /itgdata) to find the directory /stats/new-patch and basically install it for us.
3. Extract the contents of a working machine revision directly into the directory.