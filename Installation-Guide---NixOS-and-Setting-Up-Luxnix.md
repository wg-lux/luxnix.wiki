# Installation Guide - NixOS and Setting Up Luxnix

## Example: Target Machine (Lenovo/c-01)
### Initializing

1. Use the booted USB stick.
2. Press `F2` to access the boot menu (for Lenovo).
3. Disable the following options:
   - `Fast Boot`
   - `Secure Boot`
4. Set boot priority in the following order:
   1. `USB` (first position)
   2. `Windows Boot Manager` (second position)
5. Exit and save changes by pressing `F10`.
### Need `SSH Access`
1. To check the IP run `ifconfig`
2. To check connection run `ping ip_address` (optional)  
3. To connect with the target machine: in source computer run `ssh nixos@IP` and then password, initially it looks like `[nixos@nixos:~]$`.  
4. To get the key, in the source machine run `cat ~/.ssh/id_ed25519.pub` and copy the key.  
5. In the target machine terminal run `nano ~/.ssh/authorized_keys` and paste the key and save it.  
6. In the target machine, to set the permission run `chmod 600 ~/.ssh/authorized_keys`.
   -  For confirmation run `ls -l ~/.ssh/authorized_keys`.
### Entry in Ansible
1. Create new Entry in Ansible Inventory.
   - Open `ansible/inventory/hosts.ini`.
   - Add the server name (discuss first) in group for example, under `[language_english],all,managed ` add `c-01`.
   - Provide Ansible Host IP for example for c-01 “Aglnet Ip: 176.16.255.131” so, `c-01 ansible_host=172.16.255.131`.
   - IMPORTANT POINT : If added in the base server then IP must be the one which is defined in `OpenVPN`.
2. Consider `generic_settings.vpnIp: '"172.16.255.131"` in the `c-01.yml` file.
3. `ansible/site.yml`, also has name, hosts, and roles.
4. Create host_vars:
   - Example `ansible/inventory/host_vars/{hostname}.yml`.
   - if changes made here then run `bnsc` if doesn't work, first run `direnv allow`.
5. Verify **ssh connection** run `ssh nixos@192.168.179.xxx`.
6. In target system
   - run `sudo nixos-generate-config`.
   - Check resulting hardware configuration at `/etc/nixos/hardware-configuration.nix` using command `cat /etc/nixos/hardware-configuration.nix`.
7. Run `bnsc` it will built the nixos configuartion settings `systems/x86_64-linux/{hostname}/default.nix`.
8. Create `disks.nix` file next to host systems **default.nix** `systems/x86_64-linux/{hostname}/disks.nix` and also `systems/x86_64-linux/{hostname}/boot-decryption-config.nix`
    -  Code reference from other clients for example `systems/x86_64-linux/s-01/disks.nix`.
    -  Add only `{}` in `systems/x86_64-linux/{hostname}/boot-decryption-config.nix`, to avoid any error.
    -  {} it avoid stherror:syntax error, unexpected end of file at systems/x86_64-linux/c-01/boot-decryption-config.nix:1:1:
    -  Initially keep the `boot-decryption-stick.enable = false` in `systems/x86_64-linux/{hostname}/default.nix`.
    - **Disks.nix** is for encryption/decryption of the hardware.
9. Now run `lsblk`, check the name for hardwares and use it in `disks.nix` file.
    - For example **sdb** might be  for hardware so `device = /dev/sda`.
    - After running the lsbk you will see the storage capacity, don't consider the usb here, in **c-01** case its `nvme0n1` so in **disks.nix**, `device = "/dev/nvme0n1";` (existing partitions will be erased during the process).
  
### Developing flake.nix
1. First `git add .`
2. Run `direnv reload`
3. To create the  flake.nix, first consider the system name and IP, run installer `nix run github:nix-community/nixos-anywhere -- --flake '.#xx' nixos@192.168.179.XXX`.
   - `nix run github:nix-community/nixos-anywhere -- --flake '.#c-01' nixos@192.168.0.205` run in source terminal.
4. Run `nix run github:nix-community/nixos-anywhere -- --flake '.#{hostnamme}' nixos@ip`.
5. For exmaple `nix run github:nix-community/nixos-anywhere -- --flake '.#c-01' nixos@192.168.0.205`.
6. Expected error (resolved): **error: The option `hardware.graphics.enable' has conflicting definition values: then add   hardware.graphics.enable = lib.mkForce false; **
   - In `systems/x86_64-linux/c-01/default.nix`, add `desktop.enable = true;`, consider **desktop.enable = true** also enable the `common.enable = true`.
   - In `ansible/inventory/group_vars/all.yml`, group_roles: custom_packages.enable: "true" custom_packages.cloud: "true" common.enable: "true"
### Moreover,
1. run `nano `~/.ssh/authorized_keys`.
2. Remove the IP lines.
3. Run ssh local_IP for example, `nixos@xxx.xxx.xxx.xxx`
4. Create `/homes/x86_64-linux/admin@{hostname}/default.nix`.
5. Create the secrets file for the host `/homes/x86_64-linux/admin@{hostname}/secrets.yaml`.
6. Look fo the openvpn client in `modules/nixos/roles/aglnet/client/default.nix`
### Adding keys to OpenVpn
1. Now, the keys need to be added to `/etc/openvpn`. Currently, this was done by transferring the files via USB. After sharing the files, continue the setup on the target machine.

### Installing Git, cloning repo and further steps
1. Install git  `nix-shell -p git`.
2. Run `git clone https://github.com/wg-lux/luxnix ./lx-production` check teh url first
3. `nho` command will not recognised yet. So, run ` sudo nixos-rebuild switch -–flake`.
4. Reboot the system if required.
5.  run  `nh os build .` 
6. run `nho`
7. run `nhh`
8. run `sudo reboot`
9. Now define the ip (like that **`{ "172.16.255.131" = [ "c-01" "c-01.intern"];` }**) in `modules/nixos/luxnix/generic-settings/network/default.nix` so *s-01* could access *c-01* for its machine.
10. Developing the devenv for the first time by running ` direnv allow`
11. For host/clients in managed group.
    - run `blxv` as c-01 in **manage group**
    - It uses the inventory to create secret files.
    - It deletes the file and again creates automatically considering the roles/groups.
12. then, run command `run-ansible`.
13.  Run `ansible-vault view …secretfile link of c-01……_password`, check the commplete ocrrect command first.
14.  Direnv allow
15.  Run ansible run nho sudo reboot
### Note: Default password for the first time is *theater-chief* to sign in in the target system

### Boot description stick (if required)
1. Creating a USB decryption stick, run `sudo boot-decryption-stick-setup` its in path `modules/nixos/luxnix/boot-decryption-stick`.
2. The script generates a Nix configuration file `systems/x86_64-linux/${hostname}/boot-decryption-config.nix`.
3. Import the configuration in your system configuration file. Example (`gc-06/default.nix`)
   - add  ./boot-decryption-config.nix  in import, check others for reference
4. Run `lsblk`
5. select for usb stick, one is already used for hardware,and its stick.
6. cat  systems/x86_64-linux/${hostname}/boot-decryption-config.nix.
