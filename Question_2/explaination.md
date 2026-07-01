# Command Explanations - Question 2

- `mkdir project_workspace`: I initialized a new directory to serve as the dedicated, secure container for our project documentation.
- `ls -ld project_workspace`: I reviewed the initial permissions assigned to this newly created directory to establish a baseline before making security changes.
- `umask`: I checked the system's default permission mask, which outputted 022, explaining why the initial directory was created with 755 permissions.
- `chmod 770 project_workspace`: I hardened the directory's security by granting full read, write, and execute privileges strictly to the owner and group, while completely denying access to everyone else.
- `chown $USER:staff project_workspace`: I explicitly enforced the correct user and group ownership on the workspace to ensure the access controls function exactly as intended.