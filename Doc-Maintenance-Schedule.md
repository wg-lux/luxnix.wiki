Documentation: Maintenance Schedule #7 // IN Progress
# NixOS Major Release Migration

File `flake.nix` in Luxnix 
```
 inputs = {
	nixpkgs.url = "github:nixos/nixpkgs/nixos-24.11";
 	. . . 
}
```
To update the current version `nixos-24.11`
- Run `nfu` fallback `nix flake update`
  - Refreshes the versions of your dependencies (like nixpkgs) used in Nix project but it doesn’t apply them to system.
- `nho` fallback `nh os switch`
- `nhu` fallback `nh os --update`
- `sudo nixos-rebuild switch --flake`  

## nixos-upgrade backup
- Run `systemctl list-timers`
- Details about the nixos-upgrade.timer:
  - `systemctl cat nixos-upgrade.timer`
- File `modules/nixos/luxnix/maintenance/audo-update/default.nix` shows system is configured to run nixos-upgrade.timer automatically.
  - It runs daily at the time specified by `dates = "08:49"`
  - It fetches from the flake `flake = "github:wg-lux/luxnix"`
  - It does the upgrade using `nixos-rebuild switch --flake github:wg-lux/luxnix -L`
  - Manual `nfu` equivalent to `nix flake update`
## postgresql Backup
- List of all timers `systemctl list-timers`
- For details `systemctl cat postgresqlBackup.timer`
- Actual service `systemctl cat postgresqlBackup.service`
- File `modules/nixos/services/postgres/default.nix` has the definition of teh timer.
