This is for testing the `sway-xkb` plugin.

# Installing Ubuntu in a virtual machine

1. Create a disk image:
```
qemu-img create -f qcow2 ubuntu.qcow2 30G
```

2. Define common qemu command and arguments:
```
q=( qemu-system-x86_64 -m 3G -enable-kvm -drive file=./ubuntu.qcow2,index=0,media=disk,format=qcow2 )
```

3. Download Ubuntu and boot from LiveCD:
```
"${q[@]}" -cdrom ./ubuntu-26.04-desktop-amd64.iso -boot d -drive
```

4. Install Ubuntu in the VM

5. Run qemu without CD:
```
"${q[@]}"
```

6. Run `sudo apt install sway foot wmenu` inside the VM

7. Log out of GNOME session (if you were logged in)

8. Press Ctrl+Alt+2 to switch to qemu monitor (not Ctrl+Alt+F2!)

9. Enter command: `sendkey ctrl-alt-f3`

10. Press Ctrl+Alt+1 to switch to the VM back (not Ctrl+Alt+F1!). You should see Linux console inside the VM

11. Log in

## < if first run >
12. Run `mkdir ~/.config/sway && cp /etc/sway/config ~/.config/sway/config`

13. Edit `~/.config/sway/config`. Particularly, you may want to do the following:
```patch
-set $menu wmenu-run
+bindsym $mod+p exec wmenu-run
```

14. Set up multiple keyboard layouts:
```
cat >> ~/.config/sway/config <<EOF

input type:keyboard {
    xkb_layout "us,ru"
    xkb_options "grp:alt_space_toggle"
}
EOF
```

15. Adjust font size in foot: run
```
mkdir ~/.config/foot;
cat > ~/.config/foot/foot.ini <<EOF
[main]
font=monospace:size=12
EOF
```

## < /if first run >

16. Run sway: simply run `sway`

17. Remember key bindings: Win+Enter: open terminal, Win+p: run wmenu