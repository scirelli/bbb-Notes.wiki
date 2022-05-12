# Examples
Examples can be found installed at `/var/lib/cloud9/BeagleBone/Black/`


# Kernel Module Notes
### Useful commands
* `lsmod` list installed kernel modules
* `sudo insmod <module name>.ko` install a loadable kernel module (LKM)
* `sudo rmmod <module name>` uninstall a LKM
* `sudo tail -f /var/log/kern.log` follow the kernel logs to see module logs
* 

Drivers have a class name and a device name. In Listing 2, ebb is used as the class name, and ebbchar as the device name. This results in the creation of a device that appears on the file system at /sys/class/ebb/ebbchar.