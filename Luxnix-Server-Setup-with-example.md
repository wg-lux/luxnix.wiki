## 🚀 LuxNix Deployment Guide example `setting up server gs-01`

While booting the server for gs-01, use the command: ```no mode select```.
Then, open the terminal and run passwd to set the password. This password will be used on the machine where you're applying the configuration - for example, gc-08.

Important: Make sure the system does not go to sleep, otherwise the configuration build will fail..

This guide walks you through deploying a NixOS system using [`nixos-anywhere`](https://github.com/nix-community/nixos-anywhere), cloning the LuxNix repo, and configuring it.

---

## 🖥️ Step 1: SSH into the Target Machine

```bash
ssh 192.168.0.219
```

- type `yes`.
- This may fail due to incorrect default username.

Instead, connect with the correct user:

```bash
ssh nixos@192.168.0.219
```
If the key is already present (often it's one of the last entries), you need to delete it. To do this:
```
nano ~/.ssh/known_hosts
```
Navigate to the line you want to delete and press Alt + Del  to delete the line.
Save and exit the file by pressing .

Then exit the session:

```bash
exit
```

---

## 📦 Step 2: Clone the LuxNix Repository

```bash
git clone https://github.com/wg-lux/luxnix lx-production
cd lx-production
git checkout main   # Or any relevant branch
```
now, for example:
```bash
lx-production on  main is 📦 v0.1.0 via 🐍 v3.12.11 
```
---

## 🛠️ Step 3: Deploy via `nixos-anywhere`

Use the following command to deploy the system:

```bash
nix run github:nix-community/nixos-anywhere -- --flake '.#gs-01' nixos@192.168.0.219
```

- Enter the password when prompted.

---

## 🔐 Step 4: Deploy OpenVPN Secrets

Ensure the OpenVPN secrets are placed at: ```/etc/openvpn```

```
cd ~
ssh 192.168.0.219
nano ~/.ssh/known_hosts as of WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
Delete the entries and then try agin
ssh 192.168.0.219
if  * Warning: can't find id_ed25519; skipping
then:  ssh-keygen -t ed25519
exit
cd ~           
cd gs-01-creds to check
cd ..
check dir:pwd if /home/admin
scp gs-02-creds/* 192.168.0.219:/etc/openvpn/
sudo reboot     
sudo systemctl restart openvpn-aglnet.service 
```

This should be done securely.

---

## 📁 Step 5: Manually Pull `luxnix` to Production Directory

Manually clone `luxnix` to: ``` /home/admin/lx-production ```

> ⚠️ **Note:** This step is currently manual and should be automated in future iterations.

---

## ⚙️ Step 6: Configuration Path 

To inspect or change the configuration path, open:

```
homes/x86_64-linux/admin@gs-01/default.nix
```

Look for the following line:

```nix
luxnix.generic-settings.configurationPath = "dev/luxnix";
clone LUXNIX here dev/luxnix
```

This is the default path. Modify it if you need a different configuration.

---

