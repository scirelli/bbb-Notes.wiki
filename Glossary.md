**LKM**:  
loadable kernel module.
<br/><br/>
**Character device**:  
A character device typically transfers data to and from a user application — they behave like pipes or serial ports, instantly reading or writing the byte data in a character-by-character stream. They provide the framework for many typical drivers, such as those that are required for interfacing to serial communications, video capture, and audio devices. Can be accessed through device files that are attached to the file system tree.
<br/><br/>
**Block device**:  
Block devices behave in a similar fashion to regular files, allowing a buffered array of cached data to be viewed or manipulated with operations such as reads, writes, and seeks. Can be accessed through device files that are attached to the file system tree.
<br/><br/>
