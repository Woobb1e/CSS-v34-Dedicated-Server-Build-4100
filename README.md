# Counter-Strike: Source v34 Dedicated Server

## Server Info
- **Game:** Counter-Strike: Source (v34)
- **Exe Version:** `1.0.0.34 (cstrike)`
- **Protocol Version:** `7`
- **Exe Build:** `11:44:53 Jan 28 2010 (4100)`
- **Emulator:** `eSTEAMATiON v2.0 RC9 UPDATE 1`

---
## Prerequisites (32-bit Libraries & Dependencies)

Since Counter-Strike: Source v34 runs as a 32-bit binary, install the required 32-bit libraries and `screen` on **Debian & Ubuntu** (64-bit) before starting the server: *(for me I tried it on Ubuntu 3.8 LTS)**

```bash
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install -y libc6:i386 libstdc++6:i386 libgcc-s1:i386 zlib1g:i386 libncurses5:i386 screen
```

## Quick Start
1. Navigate to the server directory using `cd` (for example, `/home/css`):

   ```bash
   cd /home/css
   ```

2. Run `./start.sh` to start the server in a detached `screen` session (`css`):

   ```bash
   ./start.sh
   ```

3. Connect from the game console (`~`) using:

   ```bash
   connect <server-ip>:27021
   ```

---

## Default Settings
| Setting | Default |
| :--- | :--- |
| **Port** | `27021` |
| **Starting Map** | `de_dust2` |
| **Max Players** | `12` |
| **Tickrate** | `100` |

---

## Viewing a Running Session & Fixing `Permission denied`
- **List active `screen` sessions:**

  ```bash
  screen -ls
  ```

- **Attach to the running server session (`css`):**

  ```bash
  screen -r css
  ```

- **Detach without stopping the server:** Press **`Ctrl + A`** then **`D`**.

- **If `./start.sh` gives `Permission denied`:** Grant execute permission to the script:

  ```bash
  chmod +x start.sh
  ```

- **If `screen -r css` gives `Permission denied`:** Log in with the user that owns the session and server directory, or check active processes:

  ```bash
  whoami && ps aux | grep srcds
  ```
