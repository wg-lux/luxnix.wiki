#  Changing Language Settings
## 1. Update the Language Setting in Group Vars
- Edit the machine’s group (e.g. `language_english` or `language_german`) in your inventory system.
- **Path:** `ansible/inventory/group_vars/language_english.yml`

- **Example:**
```yaml
group_roles: {}
group_services: {}
group_luxnix:
  generic_settings.language: '"english"'
```
This updates `config.luxnix.generic-settings.language`, used across system modules to configure system locale.

## 2. Manually Update Home-Manager Settings (until automation is in place)
- Make chnages for the desired language here `homes/x86_64-linux/user@hostname/default.nix`
- **Example:**
```yaml
luxnix.generic-settings = {
  enable = true;
  configurationPath = "dev/luxnix";
  language = "english";
};
```
## 3. Rebuild System Configuration
Run the following commands on the target machine:
```
1. nho     # Rebuild OS
2. nhh     # Rebuild Home
3. sudo reboot
```
## 4: Optional - After reboot, verify the language setting
```
echo $LANG
locale

```
**Note:** Please ensure to **commit the changes** with a clear and understandable message.
