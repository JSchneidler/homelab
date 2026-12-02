1. ssh-copy-id
2. `sudo visudo`: `jordan ALL=(ALL) NOPASSWD: ALL` (Add to bottom)
3. sudo apt install -y pipx
4. pipx install --include-deps ansible
5. `ansible-playbook bootstrap.yml`
6. Create Samba user: `sudo smbpasswd -a jordan`

## Other stuff
1. AdGuard → Filters → DNS Rewrites and base TLD and wildcard
   1. \*.joracle →  <your server's LAN IP>
   2. joracle →  <your server's LAN IP>
2. Removed `Domain Name: localdomain` from UD7 UI
3. Set end range of DHCP to 239 (macvlan starts at 240)
4. Approve subnet route creation in Tailnet admin console
5. `sudo pro attach <token>` - Maybe add task for this

## MISC (Installed but not using)
3. [HACS](https://www.hacs.xyz/)
	1. Run in HA container: `wget -O - https://get.hacs.xyz | bash -`

## Optional packages
- `ffmpeg`
- `p7zip-full`
- `p7zip-rar`
- `smartmontools`