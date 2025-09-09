# systemd.tmpfiles Rules in NixOS

## Note
For further reading, reference, and understanding, visit:  
[systemd.tmpfiles Documentation](https://www.freedesktop.org/software/systemd/man/latest/tmpfiles.d.html)

## What are systemd.tmpfiles Rules?
`systemd.tmpfiles` rules define how temporary files, directories, and symbolic links should be created, managed, and cleaned up in a NixOS system. These rules are processed by `systemd-tmpfiles`, which ensures that certain files and directories exist with the correct permissions and are periodically cleaned up.


## systemd.tmpfiles Rules Syntax

The basic structure of `systemd.tmpfiles.rules` follows this format:

type path mode user group age argument.

### Explanation of Each Field:

- **type**: The operation type (e.g., `d`, `f`, `L`, `Z`).
- **path**: The file or directory to be managed.
- **mode**: File permission mode (e.g., `0755`).
- **user**: The owner of the file or directory.
- **group**: The group associated with the file or directory.
- **age**: The maximum age before the file is deleted (optional).
- **argument**: Additional information (e.g., symlink target).


## **Mode**

- Each permission mode consists of three digits (sometimes four), representing different user groups:  
  - **First digit (optional):** Special modes (SetUID, SetGID, Sticky bit).  
  - **Second digit:** Owner (User) permissions.  
  - **Third digit:** Group permissions.  
  - **Fourth digit:** Others (Everyone else) permissions.  

Each permission digit is a sum of:

| Value | Permission    | Symbol |
|-------|-------------|--------|
| 4     | r           | r--    |
| 2     | w           | -w-    |
| 1     | e           | --x    |
| 0     | No permission | ---    |


### Examples:
- **First Example:**  
  - `7 = 4 (read) + 2 (write) + 1 (execute) -> rwx`
  - `5 = 4 (read) + 1 (execute) -> r-x`
  - `0 = No permissions -> ---`
  
- **Second Example:**  
  - `0700`: Only the **owner** has full access (`rwx`). Others have **no access**.

### Special Modes (First Digit)
If there are four digits, the first digit sets special permissions:

- `1xxx` - **Stickybit (`t`)** - Prevents users from deleting others' files in directories (`/tmp`).
- `2xxx` - **SetGID (`g`)** - Files inherit group ownership. Useful for shared directories.
- `4xxx` - **SetUID (`u`)** - Executed files run with the owner’s privileges.

## **Type**
| Type | Description |
|------|------------|
| **`d`** | Create a directory if it does not exist. |
| **`f`** | Create a regular file if it does not exist. |
| **`F`** | Create a regular file or truncate it if it already exists. |
| **`w`** | Write a string to a file (overwrites if the file exists). |
| **`x`** | Write a string to a file, but only if the file does not exist. |
| **`v`** | Verify the existence of a file or directory, but do not create it. |
| **`r`** | Remove a file or directory if it exists. |
| **`R`** | Recursively remove a directory and all its contents. |
| **`L`** | Create a symbolic link if it does not exist. |
| **`c`** | Create a character device node if it does not exist. |
| **`b`** | Create a block device node if it does not exist. |
| **`p`** | Create a named pipe (FIFO) if it does not exist. |
| **`h`** | Create a symlink to a directory if it does not exist. |
| **`a`** | Adjust the access mode, owner, and group of an existing file or directory. |
| **`A`** | Like `a`, but applies only if the file already exists. |
| **`Z`** | Restore the SELinux security context for an existing file. |
| **`t`** | Set extended attributes for an existing file or directory. |


---
# Systemd.tmpfiles Rules in LuxNix

## cfg
This assigns the `sensitiveStorage` configuration, making it easier to reference throughout the Nix module.  
The value of `cfg` is always synchronized with **`config.endoreg.sensitiveStorage`**.
For example, **`d ${cfg.rootDir} 0700 ${cfg.user} ${cfg.group} \-`** - ${cfg.user} is a placeholder for a user name that is set in the configuration. Since `cfg` is linked to config.endoreg.sensitiveStorage, the value of **`${cfg.user}`** comes from **`config.endoreg.sensitiveStorage.user`** (or a similar setting inside that configuration). So, when the system reads **`${cfg.user}`**, it replaces it with the actual user name defined in the configuration.

---

## Path: `modules/nixos/endoreg/sensitive-storage/default.nix`

```nix
systemd.tmpfiles.rules = [
  	# USB Encrypter
  	"d ${cfg.sensitiveDirectory} 0770 admin endoreg-service -"
  	"d ${cfg.keyFileDirectory} 0700 admin endoreg-service -"
];
```

### Explanation:
- Ensures that `sensitiveDirectory` and `keyFileDirectory` exist; otherwise, they are created.
- Sets permissions to `0770`, allowing only the `admin` user and `endoreg-service` group to access it.
- Assigns ownership to the `admin` user and `endoreg-service` group.
- Does not set an automatic cleanup time (`-` in the last field).


## Path: `modules/nixos/luxnix/generic-settings/default.nix` 
```nix
systemd.tmpfiles.rules = [ 
  	"d ${cfg.secretDir} 0755 ${username} users"
	];
```
### Explanation:
- **It ensures that** `secretDir` **exists**.  
- **It sets its permissions to** `0755` **(allowing the owner to read, write, and execute, while others can only read and execute).**  
- **It assigns ownership to** `${username}` **user and the** `users` **group**.  
- **It does not set an automatic cleanup time** (since the last field is missing, meaning `systemd` will not remove it automatically).  



## Path: `modules/nixos/luxnix/vault/default.nix` 
```nix
systemd.tmpfiles.rules \= \[ 
  	"d ${cfg.dir} 0750 ${adminName} ${sensitiveServiceGroupName}"  
	\];
```
### Explanation:
- **It ensures that the directory** `${cfg.dir}` **exists**.  
- **It sets its permissions to** `0750` **(the** `${adminName}` **user (owner) has full access (read, write, execute), the** `${sensitiveServiceGroupName}` **group has read and execute permissions, others have no access).**  
- **It assigns ownership to the** `${adminName}` **user and the** `${sensitiveServiceGroupName}` **group**.  
- **It does not set an automatic cleanup time** (systemd will not remove it automatically).  

## Path: `modules/nixos/roles/aglnet/client/default.nix`
```nix
systemd.tmpfiles.rules = [  
  	"d /etc/openvpn 0750 admin users -" 
	];
```
### Explanation:
- It ensures that `/etc/openvpn` exists.
- It sets its permissions to `0750` (allowing the `admin` user full access (read, write, execute), the `users` group read and execute permissions, and no access for others).
- It assigns ownership to the `admin` user and the `users` group.
- It does not set an automatic cleanup time (systemd will not remove it automatically).

## Path: `modules/nixos/roles/aglnet/host/default.nix`
```nix
systemd.tmpfiles.rules = [  
  	"d /etc/openvpn 0750 admin users -" 
	];
```
### Explanation:
- It ensures that `/etc/openvpn` exists.
- It sets its permissions to `0750` (allowing the `admin` user full access (read, write, execute), the `users` group read and execute permissions, and no access for others).
- It assigns ownership to the `admin` user and the `users` group.
- It does not set an automatic cleanup time (systemd will not remove it automatically).

## Path: `/home/admin/dev/luxnix/modules/nixos/roles/common/default.nix`
```nix
  systemd.tmpfiles.rules = [  
  	"d /etc/user-passwords 0700 admin users -"  
	];
```
### Explanation
- Ensures that `/etc/openvpn` exists.
- Sets its permissions to `0750`, allowing:
  - The `admin` user full access (read, write, execute).
  - The `users` group read and execute permissions.
  - No access for others.
- Assigns ownership to the `admin` user and the `users` group.
- Does not set an automatic cleanup time (systemd will not remove it automatically).


## Path: `modules/nixos/roles/endoreg-client/default.nix`
```nix
   systemd.tmpfiles.rules = [  
   	# USB Encrypter  
  	"d /mnt/endoreg-sensitive-data 0770 admin endoreg-service -" 
	];
```
### Explanation
- Ensures that the directory `/mnt/endoreg-sensitive-data` exists.
- Sets its permissions to `0770`, allowing:
  - The `admin` user (owner) full access (read, write, execute).
  - The `endoreg-service` group full access (read, write, execute).
  - No access for others.
- Assigns ownership to the `admin` user and the `endoreg-service` group.
- Does not set an automatic cleanup time (systemd will not remove it automatically).


## Path: `modules/nixos/roles/lx-anonymizer/default.nix`
```nix
systemd.tmpfiles.rules = [  
  	"d ${cfg.rootDir} 0700 ${cfg.user} ${cfg.group} -" 
  	"d ${cfg.rootDir}/data 0700 ${cfg.user} ${cfg.group} -"  
  	"d ${cfg.rootDir}/tmp 0700 ${cfg.user} ${cfg.group} -"  
	];
```
### Explanation:

- Ensures that `${cfg.rootDir}`, `${cfg.rootDir}/data`, and `${cfg.rootDir}/tmp` exist; if not, they are created.
- Sets permissions to `0700`, allowing only `${cfg.user}` and `${cfg.group}` to access them.
- Assigns ownership to `${cfg.user}` and `${cfg.group}`.
- The `-` in the last field means no automatic cleanup time is set.

    

## Path: `modules/nixos/roles/server/default.nix`
```nix
 tmpfiles.rules = [  
    	"L+ /usr/local/bin - - - - /run/current-system/sw/bin/"  
  	];
```
### Explanation
- **Creates or replaces a symbolic link** at `/usr/local/bin`, pointing to `/run/current-system/sw/bin/`.  
- **The symlink will be created** at `/usr/local/bin`.  
- **`- - - -` (Unused Fields):** These dashes indicate that no specific user, group, permissions, or aging rules are set.  
- **`/run/current-system/sw/bin/`:** This is where system-wide binaries are stored in **NixOS**.  
- **It ensures executables managed by Nix** are accessible from `/usr/local/bin/`, making them easier to use.  


## Path: `modules/nixos/services/postgres/default.nix`
```nix
systemd.tmpfiles.rules = [ 
  	"d ${cfg.backupLocation} 0700 postgres postgres -"  
	];
```
### Explanation
- Ensures that the directory `${cfg.backupLocation}` exists.
- Sets its permissions to `0700`, allowing:
  - The `postgres` user (owner) full access (read, write, execute).
  - The `postgres` group **no access**.
  - Others **no access**.
- Assigns ownership to the `postgres` user and the `postgres` group.
- Does not set an automatic cleanup time (systemd will not remove it automatically).


## Path: `modules/nixos/services/traefik/default.nix`
```nix
systemd.tmpfiles.rules = [ 
  	"d /etc/traefik/config 0755 root root -"  
	];
```
### Explanation
- Ensures that the directory `/etc/traefik/config` exists.
- Sets its permissions to `0755`, allowing:
  - The `root` user (owner) full access (read, write, execute).
  - The `root` group read and execute permissions.
  - Others read and execute permissions.
- Assigns ownership to the `root` user and the `root` group.
- Does not set an automatic cleanup time (systemd will not remove it automatically).

........
 ## Path: `modules/nixos/services/virtualisation/podman/default.nix`  
 Ensure docker socket has correct permissions
```nix
systemd.tmpfiles.rules = [
    "d /run/docker 0750 root docker -"
    "z /run/docker.sock 0660 root docker -"
    ];
```
### Explanation
- **Ensures that `/run/docker` exists** as a directory.  
- **Sets its permissions to `0750`**, allowing:  
  - `root` full access (read, write, execute),  
  - `docker` group read and execute permissions,  
  - No access for others.  
- **Ensures that `/run/docker.sock` exists** with proper security context.  
- **Sets its permissions to `0660`**, allowing:  
  - `root` and `docker` group to read and write,  
  - No access for others.  
- **Does not set an automatic cleanup time** (systemd will not remove these files automatically).  

## Path: `modules/nixos/services/virtualisation/vfio/default.nix`
```nix
systemd.tmpfiles.rules = 
  	mapAttrsToList tmpfileEntry cfg.sharedMemoryFiles;
```
### Explanation
- Uses `mapAttrsToList` to transform `cfg.sharedMemoryFiles` into a list of temporary file rules.
- These rules are then applied as `systemd.tmpfiles.rules`, ensuring that the specified shared memory files are properly managed.
- The configuration allows defining multiple shared memory files with specific attributes such as:
  - Permissions
  - Ownership
  - Other systemd tmpfiles settings

