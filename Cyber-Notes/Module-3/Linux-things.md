### Logged in Users and Open Files

* `who` - Shows who is currently logged in.
  * `-a` - more detail
  * `-b` - last system boot
  * `-d` - dead processes
  * `-u` - Shows all logged in users with idle time.
  * Some similar commands are:
    * `w` - Similar to `who` but more detailed.
    * `whoami` - Shows your own username.
    * `last` - Shows users that have ever logged in and when.
* `lsof` - Shows a list of open files.
  * `-i` - Shows the open network connections only.
  * `:port` - Shows for a specific port.
  * `+D` - Shows open files in a directory.
  * `-u` - Shows the files open by a specific user.

### Updating packages on Ubuntu/Centos

* Ubuntu: `apt`
  * `update` - Update package list.
  * `upgrade` - Upgrades all packages
  * `full-upgrade` - Remove obsolete packages.
  * `install` - Installs a package
    * `--download-only` - Only downloads the package.
      * Saved to `/var/cache/apt/archives`
  * `remove` - Removes a package.
  * `purge` - Removes a package and config files.
  * `search` - Searches for a package.
  * `show` - Shows a packages info.
  * `list` - Shows installed packages.
* `yum`
  * `update` - Update all packages.
  * `install` - Installs a package.
    * `--downloadonly` - Only downloads the package.
    * `--downloaddir=<path>` - Specifies download path.
  * `remove` - Removes a package.
  * `search` - Searches for a package.
  * `info` - Shows package info.
  * `list` - List installed packages.
* `dpkg`
  * dpkg is a low level package manager.
  * apt uses dpk under the hood. Apt also handles dependencies, dpkg does not.
  * `dpkg -i <.deb>` - Installs a .deb file.
    * `-P` - Removes a package and its config files.
    * `-r` - Removes a package.
    * `-l` - Lists all installed packages.
    * `-L` - Lists all files installed by a package.
    * `-S` - Find which package owns a file.
    * `-s` - Shows package info.
    * `-x` - Extract a .deb without installing.
* `rpm` - How to install an rpm.
  * Use either `yum, dnf, rpm`
    * `yum` - Handles dependencies
      * `sudo yum localinstall package.rpm`
    * `dnf` - Handles dependencies
      * `sudo dnf install package.rpm`
    * `rpm`
      * `-i` - install
      * `-Uvh` - Upgrade existing package.
      * `-e` - Remove package.
      * `-qa` - Query installed packages.
      * `-ql` - Shows files installed by a package.
      * `-qi` - Shows package info.
      * `-qf` - Sees what package owns a file.
* `pip`
  * Install pip first: `sudo apt install python3-pip -y`
  * `pip3 install <package>`
  * `pip3 install requests==2.28.0` - Install a specific version
  * `pip3 install -r <.txt>` - Install from a requirements file.
  * `pip3 uninstall` - uninstall
  * `list` - Lists packages.
  * `show` - Shows package info
* `.whl` files
  * .whl files are prebuilt python package libraries.
  * Wheel is the modern standard for python packages.
  * Much faster than building from source.
  * `pip3 install package.whl` - Installs a .whl file.
* Repo Sources
  * apt
    * Main Sources: `/etc/apt/sources.list.d/`
    * New repo:
      * `sudo add-apt-repository ppa:example/ppa`
      * Or manually by adding it to `sources.list.d` folder.
  * yum
    * Main Sources: `/etc/yum.repos.d`
    * Add a repo file to `yum.repos.d`
    * Edit via `sudo yum-config-manager --add-repo https://repo.com/yum`

### Change boot order with grub

```
cat /etc/default/grub

It will show GRUB_DEFAULT=0 most likely.
Based on our grub configuration we can change the default.

Easiest way to find options is:
sudo grep -E "menuentry|submenu" /boot/grub/grub.cfg | cat -n

This will show our boot options and a line number.
We can change GRUB_DEFAULT to the corresponding number.
OR we can change it to the name.
```

* After changes run either:
  * `sudo update-grub`
  * `sudo grub-mkconfig -o /boot/grub/grub.cfg`
* We can also just boot into an entry on the next reboot only.
  * `sudo grub-reboot <entry>`

### Mounting remote drive from windows to linux

```
We can do this via cifs

sudo apt install cifs-utils -y
sudo mount -t cifs //windows-ip/share /mnt/windows -o username=<user>,password=<pass>

sudo mount -t cifs //192.168.1.101/sharename /mnt/windows-share \
  -o username=Administrator,password=Password123,vers=3.0,\
uid=$(id -u),gid=$(id -g),file_mode=0777,dir_mode=0777
```

### 

### Chroot

* chroot = changeroot
* Changes the apparent root directory for a process.
* Processes can't see or access anything outside of the "chroot jail"

```
# Basic chroot
sudo chroot /path/to/newroot

# Run specific command in chroot
sudo chroot /path/to/newroot /bin/bash

# Run as specific user
sudo chroot --userspec=username:group /path/to/newroot /bin/bash
```

This can be useful for system recovery, security isolation, testing software.

If you find yourself in a chroot jail and you are root you can potentially escape.

```
mkdir /tmp/escape
chroot /tmp/escape
cd ../../../
```

### Python virtual environments

* Creation:
  * `python3 -m venv <name>`
* Why:
  * Protect system python modules.
  * Conflicting dependencies. (project A needs 2.8 and project B needs 2.5)

### Parted/gparted

* parted/gparted are tools to manage disk partition tables and partitions.
  * parted is cli
  * gparted is a gui frontend
* parted non-interactive mode:
  * `-l` - Lists all disks and their partition layouts
  * `sudo parted -s /dev/sdb mklabel gpt` - Creates a new GPT partition table.
  * `sudo parted -s /dev/sdb mkpart primary ext4 1MiB 100%` - Creates a new partition that uses the whole disk.
* parted interactive mode:
  * `mklabel gpt` - Makes a new GPT partition table.
  * `mkpart primary ext4 1MiB 20GiB` - Creates a 20GB EXT4 Partition starting at 1MB offset
  * `mkpart primary linux-swap 20GiB 24GiB` - Creates a 4GB swap partition.
  * `mkpart primary ext4 24GiB 100%` - Fills remaining space with a third partition

### /etc/fstab

* system config file that defines which filesystems get mounted at boot.
* Every line describes one mount.

### Mounting ISO

* `for iso in $(find -name "*.iso" -type f); do sudo mkdir -p /mnt/iso/$(basename "$iso" .iso) && sudo mount -o loop $iso /mnt/iso/$(basename "$iso" .iso); done`

### fsck

* Checks and repairs filesystems.
* Can't be run on a mounted filesystem.
* `sudo fsck /dev/sdb1` - checks /dev/sdb1 for errors
  * `-y` - Answers yes to all prompts - Auto repair
  * `-n` - Dry run
  * `-f` - Force check even if it appears clean
  * `-A` - Check all listed in /etc/fstab

### SCP

* `-r` - Copy entire directory
* `-P` - scp over a specific port.
* ipv6 can be done with the address in brackets
  * `scp /file root@[fe80::c251]:/dest`

### Man pages and locating binaries

* `man` is basically documentation for a command.
  * There are different levels of man pages.
    * 1 - User commands
    * 2 - System calls
    * 3 - Library functions
    * 4 - Special files
    * 5 - File Formats and config files
    * 6 - Games
    * 7 - Miscellaneous
    * 8 - System admin commands
    * 9 - Kernel routines
* `which -a` - Shows all instances of a command.
  * For instance, `which -a python3` would probably show something in `/usr/bin and /bin/`
* `whereis` - Shows where a command is located, it’s configuration files, and the manual.
* `whatis` - Shows all available man pages for a command as some have multiple layers.

### Viewing system resources

* `top` - Built in process monitor.
  * %cpus
    * us - User processes.
    * sy - System processes.
    * id - idle.
    * wa - I/O wait. High means waiting on storage.
    * st - Steal time, time the hypervisor took to serve other guests.
* `htop`- htop is basically just top but with a usable interface.
  * Shows the command ran better imo.
* `ps` - process snapshot.
  * `aux` - shows all processes, full format.

### Telnet

* `telnet <ip> <port>`
  * `telnet` - is the basic interface for the telnet protocol.
  * Can be used for banner grabbing.
* Use cases:
  * Port connectivity testing.
  * Banner grabbing.
  * Protocol debugging
* Limitations
  * No encryption
  * No advanced features.
  * Firewall/IDS visibility

### Finding & Manipulating Files

* `find` - Real-time file system search.
  * Walks the file system and evaluates an expression against each file.
  * `find <path> <criteria>`
    * `-name` - by name
    * `-iname` - case-insensitive
    * `-type` - By type
      * f - file
      * d - directory
      * l - symlink
      * b - block
      * c - char
    * `-size` - By size
      * \+ - larger than
      * \- - less than
    * `-mtime` - modification time
    * `-amin` - By time since last accessed
    * `-perm` - by permissions
    * `-user` - by user
    * `-group` - by group
  * Actions can be applied to found files:
    * `-delete` - Delete matching files
    * `-exec` - Execute a command on matching files.
* `cp` - Copy files & directories
  * `-r` - recursive (required for directories.)
  * `-p` - Preserve permissions, timestamps, and ownership.
  * `-a` - Combines r & p and preserves symlinks
  * `-n` - never overwrite
* `locate` - Searches pre-built databases instead of walking file system. Dramatically faster than `find` for name-based searches but results are only as current as last db update.
  * `-i` - case-insensitive
  * `-c` - Count matches instead of listing.
  * `-l` - limit results
  * `-regex` - Regex matching.
* `dd` - Copies data byte-by-byte at the block level. Used for disk imaging, creating files of specific sizes, and performance testing.
  * `sudo dd if=<path_to_iso> of=<device> bs=4M status=progress conv=fsync`
    * Creates a bootable USB from an ISO
  * `if` - input file/device
  * `of` - output file/device
  * `bs` - Block size. Default is 512 bytes, which can be very slow. `4M` is a good default.
  * `count` - Number of blocks to copy
  * `status=progress` - show progress.
  * `conv=fsync` - Sync to disk before finishing.
  * `conv=noerror,sync` - Continue on read errors, pad with zeros.
  * `skip / seek` - Skip input blocks, seek in output.
* `grep` - Searches for patterns
  * Options
    * `-r` - Recursive search through a directory
    * `-i` - case-insensitive
    * `-n` - show line numbers
    * `-rl` - Show only filenames containing matches.
    * `-rL` - Show only filenames WITHOUT matches.
    * `-c` - Count matches per file
    * `-v` - Show lines not matching
  * Context Lines:
    * `-A <#>` - Show # lines after each match.
    * `-B <#>` - Show # lines before each match.
    * `-C <#>` - Show # lines before/after each match
  * Extended regex
    * `-E` - supports `+ ? | ()` without escaping.

### Compression and Encryption Tools

* `tar` - Archive creation and extraction
  * `-c` - Create archive
  * `-x` - Extract archive
  * `-t` - List contents without extracting
  * `-f` - Specify the archive filename
  * `-v` - Verbose
  * `-z` - gzip compression
  * `-j` - bzip2 compression
  * `-J` - xz compression
  * `-p` - Preserve permissions
  * `-h` - Follow symlinks and include target files instead of links.
* `xz` - High-Ratio compression
  * Uses the LZMA2 algorithm.
  * `xz file.log`
    * Compress a file
    * Produces `file.log.xz`
    * Replaces the original file
  * `-k` - Keep the original
  * `-d` - Decompress
  * `-l` - show archive information
  * `-1` - Fast compression
  * `-9` - Maximum compressiom
  * `-9e` - Extreme mode.
* `7z` - High compression with native encryption
  * `sudo apt install p7zip-full`
  * `7z a <name> <folder>`
    * `a` - Add files to archive
    * `b` - benchmark
    * `d` - delete files from archive
    * `x` - extract files keeping directory structure.
    * `e` - extract files without directory names.
    * `-p` - Encrypts with a password
    * `-mx` - Compression level.
* `bzip2 (bz,bz2)` Middle-ground compression
  * Better than gzip, worse than xz.
  * `bzip2 file.log`
    * Replaces file.
  * `-k` - Keep original
  * `-1` - Fast compression
  * `-9` - max compression
  * `-d` - decompress
  * `-t` - test integrity
* `gzip` - Fast universal compression
  * Has the same flags as bzip
* `zip/unzip` - Cross-platform archive
  * `sudo apt install zip unzip`
  * `zip archive <file> <file>...`
    * `-r` - recursive, zip a directory.
    * `-9` - max compression
    * `-u` - Update existing archive.
    * `-e` - Prompt for password