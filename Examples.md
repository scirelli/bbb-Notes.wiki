# Examples
Examples can be found installed at `/var/lib/cloud9/BeagleBone/Black/`


# Kernel Module Notes
## Useful commands
* `lsmod` list installed kernel modules
* `sudo insmod <module name>.ko` install a loadable kernel module (LKM)
* `sudo rmmod <module name>` uninstall a LKM
* `sudo tail -f /var/log/kern.log` follow the kernel logs to see module logs

## Give User-level Access to LKM
* Identify the sysfs entry for the device
  ```
  sudo find /sys -name <driver name>
  ```
* Identify the KERNEL and SUBSYSTEM values about which to write the udev rule
  ```
  udevadm info -a -p /sys/class/<class>/<device>
  ```
* Rules are contained in the `/etc/udev/rules.d`. A new file can be added with the above values, where the file name begins with a priority number. Using a name such as `99-<device name>.rules` creates a new rule with the lowest priority, so that it does not interfere with other device rules.
  ```
  sudo bash -c "cat > /etc/udev/rules.d/99-<device-name>.rules" << 'EOF'
  KERNEL=="<device name>", SUBSYSTEM=="<class name>", MODE="0666"
  EOF
  ```
* Install the driver
  ```
  sudo insmod <device name>.ko
  ```
* Check the permissions
  ```
  ls -l /dev/<device name>
  ```

<br/><br/>
Drivers have a class name and a device name. In Listing 2, ebb is used as the class name, and ebbchar as the device name. This results in the creation of a device that appears on the file system at `/sys/class/ebb/ebbchar`.