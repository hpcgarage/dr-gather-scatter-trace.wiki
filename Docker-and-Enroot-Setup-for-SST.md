
## Docker versus Enroot
[Enroot](https://github.com/NVIDIA/enroot) is a project from NVIDIA that provides a high-performance chroot-like sandbox for container images. While traditional Docker allows for isolation of both processes and the filesystem in a container, Enroot focused on creating a reproducible and stable environment that is compatible with HPC systems that use GPUs and/or InfiniBand. 

This page focuses on pulling and testing an existing Docker container and then testing it with enroot.

## Installing Docker

On RHEL7 
```
#Just makes further updates easier!
[]$ yum install dnf -y 
[]$ sudo dnf install 'dnf-command(config-manager)'
[]$ dnf config-manager --add-repo=https://download.docker.com/linux/centos/docker-ce.repo
```

## SST Basic Docker Usage

Pull the latest release from https://hub.docker.com/r/jwilso/sstalphacontainer/

```
~$docker login
Login with your Docker ID to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com to create one.
Username: dfjrt321
Password:
WARNING! Your password will be stored unencrypted in /home/jyoung9/.docker/config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store

Login Succeeded

~$ docker pull jwilso/sstalphacontainer:10.0.0_alpha
10.0.0_alpha: Pulling from jwilso/sstalphacontainer
8a29a15cefae: Pull complete
3ee6cf416d3b: Pull complete
6cd4ef9c8913: Pull complete
bc2b0503888d: Pull complete
59cd38e08fa1: Pull complete
d54edb4e574a: Pull complete
2874c909fdbb: Pull complete
72d9b69cc595: Pull complete
6efbae56f7ab: Pull complete
f00a7deea93c: Pull complete
e97191b772f3: Pull complete
Digest: sha256:44a58c7557209a5c294b6b4255c641e79007da09d12d171da4bd0ce3c26a085e
Status: Downloaded newer image for jwilso/sstalphacontainer:10.0.0_alpha
docker.io/jwilso/sstalphacontainer:10.0.0_alpha
```

### SST Docker Testing

Using the basic instructions posted [here](http://sst-simulator.org/SSTPages/SSTUserHowToUseSSTWithDocker/), you can test your new Docker container with a host-mounted "workspace" folder and by cloning the sst-elements repo into your shared folder. 

```
# Print out the ID/name for your SST image
[]$ docker image ls
REPOSITORY                 TAG                 IMAGE ID            CREATED             SIZE
jwilso/sstalphacontainer   10.0.0_alpha        c6bf4f8d2b07        6 months ago        2.35GB

#Create a directory to share data within the container. Remember that you can't "edit" the container so you have to use volumes or host-mounted directories to save your own test data.
[]$ mkdir /localscratch/jyoung9/sstbuild

#Clone sst-elements into this shared directory
[/localscratch/jyoung9/sstbuild]$ git clone -b devel https://github.com/sstsimulator/sst-elements.git

#Launch the SST Docker container with the following parameters:
# -i for interactive, -t for terminal
# -v map an external volume to a SST directory (sstbuild->workspace)
# -e map the container user to have the same UID as your normal user. This helps with file permissions for shared files.
# then pass the docker name/Image ID and the command to run (/bin/bash in this case)
[]$ docker run -i -t -v /localscratch/jyoung9/sstbuild:/build/workspace -e LOCAL_USER_ID=`id -u $USER` c6bf4f8d2b07 /bin/bash

#Test the cloned SST elements repo 
[sstuser@cdce5fa507d1 workspace]$ ls /build/workspace/
sst-elements

sstuser@cdce5fa507d1 workspace]$ sst /build/workspace/sst-elements/src/sst/elements/simpleElementExample/tests/test_simpleComponent.py
... output ...
Component Finished.
Simulation is complete, simulated time: 25 us
```

### Backing up and moving Docker containers
For SST, you shouldn't need to backup your container unless you make commits to the container itself. However, to do so you can run the following commands:

```
#Back up the container to a tarball
[]$docker save -o sst_backup.tar c6bf4f8d2b07

#Copy the tarball to another machine and restore it 
[]$docker load −i ∽/sst_backup.tar
```


## Enroot
We likely want the hardened version of Enroot with caps because 1) PACE will require hardened image support and 2) we need users to be able to create and use containers. 

```
$ wget https://github.com/NVIDIA/enroot/releases/download/v3.1.1/enroot-hardened_3.1.1-1_amd64.deb
$ wget https://github.com/NVIDIA/enroot/releases/download/v3.1.1/enroot-hardened+caps_3.1.1-1_amd64.deb
$ sudo dpkg -i enroot-hardened+caps_3.1.1-1_amd64.deb enroot-hardened_3.1.1-1_amd64.deb
(Reading database ... 190276 files and directories currently installed.)
Preparing to unpack enroot-hardened+caps_3.1.1-1_amd64.deb ...
Unpacking enroot-hardened+caps (3.1.1-1) over (3.1.1-1) ...
Selecting previously unselected package enroot-hardened.
Preparing to unpack enroot-hardened_3.1.1-1_amd64.deb ...
Unpacking enroot-hardened (3.1.1-1) ...
Setting up enroot-hardened (3.1.1-1) ...
Setting up enroot-hardened+caps (3.1.1-1) ...
```

### Importing the Docker image into Enroot

```
$docker images
REPOSITORY                 TAG                 IMAGE ID            CREATED             SIZE
jwilso/sstalphacontainer   10.0.0_alpha        c6bf4f8d2b07        5 months ago        2.35GB
```
Import the docker image into Enroot, which will create a squashfs based container
```
$enroot import dockerd://jwilso/sstalphacontainer:10.0.0_alpha
[INFO] Fetching image

eae5ab649f976a26dcb041b157619e5638463c58c26c1a23f8ecd25acd444782

[INFO] Extracting image content...
[INFO] Creating squashfs filesystem...

Parallel mksquashfs: Using 4 processors
Creating 4.0 filesystem on /home/jyoung9/Downloads/enroot/jwilso+sstalphacontainer+10.0.0_alpha.sqsh, block size 131072.
[============================================================================================================================================================================================/] 30449/30449 100%

Exportable Squashfs 4.0 filesystem, lzo compressed, data block size 131072
        uncompressed data, compressed metadata, compressed fragments, compressed xattrs
        duplicates are removed
Filesystem size 2079068.02 Kbytes (2030.34 Mbytes)
        95.93% of uncompressed filesystem size (2167173.01 Kbytes)
Inode table size 233684 bytes (228.21 Kbytes)
        32.82% of uncompressed inode table size (711944 bytes)
Directory table size 234371 bytes (228.88 Kbytes)
        50.10% of uncompressed directory table size (467797 bytes)
Number of duplicate files found 2429
Number of inodes 18622
Number of files 14781
Number of fragments 1041
Number of symbolic links  1863
Number of device nodes 0
Number of fifo nodes 0
Number of socket nodes 0
Number of directories 1978
Number of ids (unique uids + gids) 1
Number of uids 1
        root (0)
Number of gids 1
        root (0)
```

Create an Enroot container
```
enroot create --name sst jwilso+sstalphacontainer+10.0.0_alpha.sqsh
[INFO] Extracting squashfs filesystem...

Parallel unsquashfs: Using 4 processors
16856 inodes (32312 blocks) to write

[============================================================================================================================================================================================\] 32312/32312 100%

created 14781 files
created 1978 directories
created 1863 symlinks
created 0 devices
created 0 fifos
jyoung9@CloudCity:~/Downloads/enroot$ enroot list
sst
```