Here’s a **`iptraf-ng` cheat sheet** for Fedora so you can quickly use it without digging into menus every time.

---

## **📦 Install (if not installed yet)**

```bash
sudo dnf install iptraf-ng
```

---

## **▶ Start iptraf-ng**

```bash
sudo iptraf-ng
```

_(Requires sudo because it needs low-level network access)_

---

## **🏠 Main Menu Options**

|Menu Option|Shortcut Key|Description|
|---|---|---|
|**IP Traffic Monitor**|`I`|Shows live traffic per connection (source/destination, protocol, bandwidth).|
|**General Interface Statistics**|`S`|Shows incoming/outgoing bytes & packets for each network interface.|
|**Detailed Interface Statistics**|`D`|Shows protocol-level breakdown (TCP, UDP, ICMP, etc.) for an interface.|
|**Statistical Breakdown**|`T`|Shows traffic by TCP/UDP port (e.g., HTTP, SSH).|
|**LAN Station Monitor**|`L`|Shows traffic grouped by IPs on the LAN.|
|**Filters**|`F`|Create custom filters for specific IPs, subnets, or ports.|
|**Configure**|`C`|Change display settings, refresh rates, logging, etc.|
|**Exit**|`X`|Quit `iptraf-ng`.|

---

## **⚡ Quick Navigation**

- **Arrow Keys** → Move between menu options.
    
- **Enter** → Select menu item.
    
- **Q** → Quit current screen (or exit program if on main menu).
    
- **R** → Reset counters in current view.
    
- **Tab** → Switch between fields in filter configuration.
    

---

## **💡 Pro Tips**

1. To **monitor a specific interface** directly:
    
    ```bash
    sudo iptraf-ng -i eth0
    ```
    
    Replace `eth0` with your network interface (find with `ip addr`).
    
2. To **log output to a file**:
    
    ```bash
    sudo iptraf-ng -B -L /path/to/logfile
    ```
    
    `-B` = run in background, `-L` = log file path.
    
3. **Sorting**: In most views, you can press `S` to sort by bytes, packets, or addresses.
    
4. **Protocol Filter**: In IP Traffic Monitor, press `F` to filter by TCP, UDP, or specific ports.
    
5. **Reset Counters Quickly**: Press `R` inside any stats screen to zero out counters.
    

---

If you want, I can also make you a **one-line Fedora command** that launches `iptraf-ng` directly into the **IP Traffic Monitor for your main interface** so you skip the menu entirely.  
Do you want me to set that up?