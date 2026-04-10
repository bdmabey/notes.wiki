### Logged in Users and Open Files

* `who` - Shows who is currently logged in.
  * `-a` - more detail
  * `-b` - last system boot
  * `-d` - dead processes
  * `-u` - Shows all logged in users with idle time.
  * Some similar commands are:
    * `w` -  Similar to `who` but more detailed.
    * `whoami` - Shows your own username.
    * `last` - Shows users that have ever logged in and when.
* `lsof` - Shows a list of open files.
  *  `-i` - Shows the open network connections only.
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
  * 