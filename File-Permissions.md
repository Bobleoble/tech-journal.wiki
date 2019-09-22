## Groups
* Make Group: _addgroup groupname_
* Add User to Group: _usermod -aG groupname user_
## File Permissions Resource
* **drwxrwxrwx**
* d = directory
* r = read
* w = write
* x = executable
* First 3 (after d) are permissions for Owner
* Middle 3 are permissions for Group
* Last 3 are permissions for Other
## Editing File Permissions
* To edit permissions for Owner: _chmod o(+,-)(r,w,x) directory_
* To edit permissions for Group: _chmod g(+,-)(r,w,x) directory_
* To edit permissions for Other: _chmod o(+,-)(r,w,x) directory_
* To change Owner: _chown user directory_
* To change Group: _chgrp group directory_
