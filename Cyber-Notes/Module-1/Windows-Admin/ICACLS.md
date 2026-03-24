ICACLS

* Displays/Modifies discretionary access control lists (DACLs) on specified files. Applies stored DACLs to files in specified directories.
* Works on Windows Server 2016+, Win10/11.
* Must be run through an elevated cmd prompt.
* When you run icacls on a file/folder without any switches it will display the current DACL.
* Global Switches
  * `/T` - Recursive: performs the operation on all files in the current directory and all subdirectories.
  * `/C` - Continue on error: if a file error occurs the command keeps processing. Error messages are still displayed.
  * `/L` - Symbolic link: Operates on the symbolic link itself rather than following to its target.
  * `/Q` - Quiet mode: suppresses success messages.
* Arguments in Depth:
  * `/save | /restore` - These two commands work in tandem to save/restore DACLs.
    * `icacls <directory | file> /save <location>`
    * `icacls <directory | file> /restore <location>`
  * `/setowner` - changes the owner of given directory/files to the specified user.
    * `icacls <directory | file> /setowner <user>`
  * `/findsid` - Searches for all files whose DACLs explicitly mentions the given SID. Useful for auditing which resources a specific user/group has been granted access to.
    * `icacls <directory | file> /findsid <SID>`
  * `/verify` - Finds all files with ACLs that are not in canonical order or whose ACL lengths are inconsistent with their ACE counts. Helps detect corruption in security descriptors.
    * `icacls <directory | file> /verify`
  * `/reset` - Replaces the DACL on matching files with the default inherited ACL from the parent. Strips all explicit permissions and re-enables inheritance.
    * `icacles <directory/<files> /reset`
  * `/grant | /grant:r` - Grants specified access rights to a user/group. Without :r, the new perms are added to existing explicit permissions for that SID. With :r, the new permissions replace all previously granted explicit permissions for that SID.
    * `icacls <directory | file> /grant <user | group>:<perms>`
    * `icacls <directory | file> /grant:r <user | group>:<perms>`
  * `/deny` - Explicitly denies specified access rights. Deny ACEs always take precedence over allow ACEs. When you deny a permission any matching grant for that same permission is automatically removed.
    * `icacls <dir | file> /deny <user |  group>:<perms>`
  * `/remove` - Removes all occurrences of the specified SID from the DACL. The :g variant only removes grant entries. The :d variant only removes deny entries.
    * `icacls <dir | file> /remove<:g | d> <user | group>`
  * 