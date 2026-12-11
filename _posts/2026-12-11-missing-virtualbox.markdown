---
layout: post
title:  "The missing Virtualbox"
date: 2026-12-11
categories: vagrant virtualbox
---

So I had to take down a Virtual Machine the other day at short notice and when it came back up vagrant reported that there was no provider available.   

I hadn't removed Virtualbox as a package, all I did was restart the underlying host server.  

I decided to check what Virtualbox thought of this:
```
$ VBoxManage --version
WARNING: The character device /dev/vboxdrv does not exist.
         Please install the virtualbox-dkms package and the appropriate
         headers, most likely linux-headers-generic.
```
* I did have `virtualbox-dkms` installed but tried again anyway `sudo apt-get remove virtualbox-dkms`
* I tried uninstalling and re-install virtualbox and still received an error on `sudo service virtualbox status`
```
Oct 07 06:25:07 cupboard-server-2 virtualbox[574284]:  * No suitable module for running kernel found
```
* I'm not sure what happened but a full remove and reinstall of `virtualbox-dkms` fixed the issue:
```
sudo apt-get remove virtualbox-dkms && \
sudo apt-get install virtualbox-dkms
```

