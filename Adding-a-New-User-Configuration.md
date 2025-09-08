##  Adding a New User Configuration

To define users and their home settings, edit the corresponding `default.nix` file in: `homes/x86_64-linux/admin@{hostname}/default.nix`

###  Example Configuration:

```nix
{
  system_users = [
    "admin"
    "alice"
  ];

  home_configs = {
    alice = {
      cli.programs.git.email = "alice.ukw@gmail.com";  # This value should be overridden as needed
      desktops.plasma.enable = false; # This value should be overridden as needed
    };
  };
}
```


