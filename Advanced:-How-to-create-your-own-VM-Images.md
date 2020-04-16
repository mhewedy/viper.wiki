**Usually, you don't want to create your own VM images. however, if you want, you can follow the following steps:**

**The following steps need to do done once for each image you want to create:**

1. [Install Linux on VirtualBox](https://www.wikihow.com/Install-Ubuntu-on-VirtualBox)
2. [Change network settings to *Bridge*](https://www.opentechguides.com/how-to/article/virtualbox/140/vm-virtualbox-networking.html)
3. Login to the VM then run [post_create_deb.sh](https://raw.githubusercontent.com/mhewedy/viper/master/samples/post_create_deb.sh) to do required setup. *(you will have to slightly modify it to run on non-debian distro)*
4. [Export the VM as *OVA*](https://www.maketecheasier.com/import-export-ova-files-in-virtualbox/)
5. Move the exported image under `$HOME/.viper/boxes/<distro name>/<distro version>.ova`, for example in case of ubuntu 18.04, move the exported ova file to `$HOME/.viper/boxes/ubuntu/bionic.ova`

