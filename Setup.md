## Troubleshooting
* No HDMI out: See next bullet if you updated manually with something like `apt update && apt upgrade`
* Don't manually update the system use
  ```
  sudo /opt/scripts/tools/update_kernel.sh 
  ```

## Setup


### Format sdcard
```
lsblk # get sdard name
sudo fdisk /dev/mmcblk0
# at this point follow the prompts
d # delete partition
g # create new empty GPT
n # create new partition
1 # partition number 1
  # press enter pass default sizes
  # 
p # to list partitions
w # write the table.
sudo mkfs.ext4 -F /dev/mmcblk0 # format the partition
mkdir /media/sdcard
sudo mount /dev/mmcblk0 /media/sdcard
```

### Add new user
See [setup script](https://github.com/scirelli/bbb-Notes/blob/main/setup.sh).


## References
* [No HDMI Output](https://forum.beagleboard.org/t/desktop-gone-after-sudo-apt-upgrade/30904/2)
* [BBB Github Repo](https://github.com/beagleboard/beaglebone-black)
* [fdisk](https://linuxize.com/post/fdisk-command-in-linux/)
