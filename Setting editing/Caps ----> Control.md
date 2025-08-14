On **XFCE** in Fedora, you can set **Caps Lock → Control** in a few different ways.

---

## **Method 1 – XFCE Keyboard Settings (GUI)**

1. Open **Settings Manager**.
    
2. Go to **Keyboard** → **Layout** tab.
    
3. Click **Options…**.
    
4. Expand **Caps Lock key behavior**.
    
5. Select **Make Caps Lock an additional Control**.
    

✅ This is the easiest and persists across reboots.

---

## **Method 2 – Command Line (Temporary until reboot)**

```bash
setxkbmap -option ctrl:nocaps
```

---

## **Method 3 – Command Line (Permanent for XFCE)**

Create an **autostart entry** so it runs each time you log in:

```bash
mkdir -p ~/.config/autostart
cat > ~/.config/autostart/caps2ctrl.desktop <<EOF
[Desktop Entry]
Type=Application
Exec=setxkbmap -option ctrl:nocaps
Hidden=false
NoDisplay=false
X-GNOME-Autostart-enabled=true
Name=Caps to Ctrl
EOF
```

Log out and log back in.

---

If you want, I can also give you a **single `.sh` script** that will set it for XFCE and make it persistent automatically without clicking through menus.

Do you want me to prepare that?