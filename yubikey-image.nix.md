NOTE: See https://github.com/573/YubiKey-Guide/tree/pushhere for a more upstream approach.

When building the image to be written to USB (`lsblk` to figure out real `sXX` and then `sudo bash -c 'cp /nix/store/.../iso/nixos.iso /dev/sXX; sync'`) for the first time it [might be advisable](../../../Mic92/dotfiles/commit/dcc240e52fde423e2424144eef5053c29761b6d1#r72678352) to add the following line to [yubikey-image.nix](../../../Mic92/dotfiles/blob/dcc240e52fde423e2424144eef5053c29761b6d1/nixos/images/yubikey-image.nix):

```nix
users.extraUsers.root.initialHashedPassword = "";
```

Test drive à la: `nix --extra-experimental-features "nix-command flakes" run github:nix-community/nixos-generators -- --run -f vm-nogui -c yubikey-image.nix`

At least in my case without it was impossible to log on to the booted machine (vm or not) without the comprising line.

I guess it might be better to remove it again as soon as you logged on successfully for the first time and made any needed customizations followed by a `nixos-rebuild switch` or so.

Regarding [yubikey user](../../../Mic92/dotfiles/commit/dcc240e52fde423e2424144eef5053c29761b6d1#r72678370) it is no error that logon is impossible, see [NixOS manual](https://nixos.org/manual/nixos/stable/index.html#sec-user-management)

>Users created in this way do not have a password by default, so they cannot log in via mechanisms that require a password. 

I guess this is more thought to enable `su - yubikey` in the running system logged later onto.