This guide will help you get Plex Media Server running in a Linux virtual machine. We will perform all steps manually as this is a beginner tutorial. The basic steps will be:

    1. Install a Linux Virtual Machine
    2. Install Plex Media Server
    3. Map some media files


For this tutorial, we are going to be using Ubuntu Server running as a Virtual Machine. Start by downloading the Ubuntu ISO: [Ubuntu Server Download](https://ubuntu.com/download/server). 

> For the ease of the lab work, an Ubuntu ISO has been uploaded to the ISO repo for you.

You can use any hypervisor you like for the install, for this example we are going to use Proxmox. Your resource needs may vary, but for this example let's start simple with a single core, 2 Gigs of memory, and a 32 GB disk. (Keep in mind, you'll need to have space to store your media files, but this is a simple lab)

![image](https://user-images.githubusercontent.com/31197701/191659462-8b5a9c4f-77e8-4a86-a176-02c58b378768.png)

Accept the default boot option (Try or Install Ubuntu) and wait for the installer to launch. 
