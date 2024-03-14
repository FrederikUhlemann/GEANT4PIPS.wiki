How to install root on Ubuntu 22:

The simplest way is the installation via a pre-compiled binary distribution. Go to https://root.cern/install/ ![https://root.cern/install/](uploads/a97fb2dc29ee5431dbdae808206cacb1/Bild1.png)

At first install the required programs, click the corresponding link and scroll to **Ubuntu and other Debian-based distributions**.![Bild2](uploads/971056387581ff6cc0bcf38496817973/Bild2.png)

Now open the Linux-Terminal(Shortcut: Ctrl+Alt+T), and copy paste the one-liner that contains all required packages.

`sudo apt-get install dpkg-dev cmake g++ gcc binutils libx11-dev libxpm-dev libxft-dev libxext-dev python libssl-dev`![Bild3](uploads/42dc445128945af409cef0b240dec794/Bild3.png)

When their is a problem with **python** try instead: `sudo apt install python3`.

Now it is time to download the root files, go back to "https://root.cern/install/" and click on **Download the release for the desired platform and ROOT version**. Choose the latest release and then find your operating system, download the corresponding package.![Bild4](uploads/1b9117811f7981dc31352f853e382994/Bild4.png)

Move this package to a new folder, call this folder **applications**. Go with the terminal into this new folder, when you are new to **ubuntu** you can look here: "https://ubuntu.com/tutorials/command-line-for-beginners#1-overview" for help with the terminal. With `tar -xzvf filename` unpack the root package.

![Bild5](uploads/77a270d8983060cd6d2fa0059c464a6b/Bild5.png)

Now a new folder **root** was created, in this folder is the whole program. To uninstall ROOT, just delete this folder. To finish the installation we have to link ROOT in the _.bashrc_-file of the operating system. Go to the home-folder inside the terminal and do to find this file:

`nano \~/.bashrc`

At the end of this file add the following:

`source \~/applications/root/bin/thisroot.sh`

Make sure that the path points correctly to the _thisroot.sh_-file inside the new root-folder.

To check the installation just type "root" in the command line inside the terminal, when root starts, everything should work.

![Bild6](uploads/9a7d13f144e078cc1383495c70bf6663/Bild6.png)