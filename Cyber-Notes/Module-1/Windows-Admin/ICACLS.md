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
  * `/setintegritylevel` - Sets a mandatory integrity label on files. Windows integrity prevents lower-integrity processes from writing to higher-integrity objects.
    * `icacls <dir | file> /setintegritylevel <perms><Level>`
      * `L` - Low integrity - sandboxed/untrusted.
      * `M` - Medium integrity - default level for standard user processes.
      * `H` - High integrity - elevated/admin processes.
  * `/substitute` - Replaces an old SID with a new SID. Commonly used during domain migrations when user/groups change.
    * `icacls <dir | file> /substitute <SID>` 
  * `/inheritancelevel` - Controls how permission inheritance behaves on a file/folder.
    * `icacls <dir | file> /inheritancelevel:<e | d | r>`
      * `e` - Enable inheritance - The object inherits perms from parent
      * `d` - Disable inheritance and copy - stops inheriting but converts inherited ACEs to explicit entries.
      * `r`  - Disable inheritance and remove - stops inheriting and deletes all inherited ACEs
* Permission Codes Reference
  * Basic (Simple) Permissions
    * `N` - No access - Removes all perms for SID
    * `F` - Full Control - Read/Write/Modify/Execute/change perms/Take Ownership
    * `M` - Modify - Read/Write/Modify/Execute/Delete. Cannon change perms/take ownership.
    * `RX` - Read & Execute - Read/Execute. Cannot Write/Delete.
    * `R` - Read - Read. Cannot Execute/Write/Delete.
    * `W` - Create files, write/append data. Cannot read/execute.
    * `D` - Delete the file/folder only.
  * Advanced (Specific) Permissions
    * `DE` - Delete the object.
    * `RC` - Read Control - Read the security descriptor.
    * `WDAC` - Write DAC - Change the DACL.
    * `WO` - Write Owner - change the owner.
    * `S` - Synchronize - Sync access to the object.
    * `AS` - Access System Security - Access the SACL.
    * `MA` - Maximum Allowed - Request the max perms the system will allow.
    * `GR` - Generic Read - Maps to the platform-defined read permissions.
    * `GW` - Generic Write - Maps to the platform-defined write permissions.
    * `GE` - Generic Execute - Maps to the platform-defined execute permssions.
    * `GA` - Generic All - Maps to full control.
    * `RD` - Read Data / List Directory - Read file contents or list directory entries.
    * `WD` - Write Data / Add file - Write to a file or add a file to a directory.
    * `AD` - Append Data / Add Subdirectory - Append data or create a subdir.
    * `REA` - Read Extended Attributes - Read extended file attributes.
    * `WEA` - Write Extended Attributes - Write extended file attributes.
    * `X` - Execute / Traverse - Execute a file or traverse a directory.
    * `DC` - Delete Child - Delete files/subdirs. (Even without delete on the child.
    * `RA` - Read Attributes - Read basic file attributes.
    * `WA` - Write Attributes - Change basic file attributes.
  * Inheritance Flags
    * `(I)` - Inherited - This ACE was inherited from the parent container.
    * `(OI)` - Object Inherited - Files created in this folder inherit this ACE.
    * `(CI)` - Container Inherit - Subfolders in this folder inherit this ACE.
    * `(IO)` - Inherit Only - The ACE applies only to child objects, not the folder itself.
    * `(NP)` - No Propagate - Inheritance stops after one level - no grandchild objects.
* ACE Canonical Order
  * 1) Explicit Denials.
  * 2) Explicit Grants.
  * 3) Inherited Denials
  * 4) Inherited Grants.