## how to set up WSL
On Windows 11 (and Windows 10 version 2004 / Build 19041 or later), the fastest way to install and set up **WSL (Windows Subsystem for Linux)** is a single PowerShell command followed by a reboot and first-time Linux user creation.

1. **Open PowerShell as Administrator:** Prerequisite.
Open the Start menu, search for **PowerShell**, right-click it, and select **Run as administrator**.
*Verification:* The title bar shows Administrator: Windows PowerShell (or Terminal).


2. **Install WSL and Ubuntu:** 1-5 min.
Run `wsl --install` to enable WSL and Virtual Machine Platform, install the Linux kernel, set WSL 2 as the default, and download Ubuntu. To pick a different distribution first, run `wsl --list --online`, then `wsl --install -d <DistroName>`.
*Verification:* PowerShell completes without a fatal error and prompts for a reboot (if the install stalls at 0.0%, retry with `wsl --install --web-download -d Ubuntu`).


3. **Restart Your PC:** Required.
Reboot Windows so the optional virtualization features take effect.
*Verification:* After signing back in, your Linux distro finishes its first-boot setup automatically or appears in the Start menu.


4. **Create Your Linux Account and Update Packages:** 2 min.
When prompted on first launch, enter a Linux username and password (separate from your Windows sign-in). Then update packages with `sudo apt update && sudo apt upgrade`.
*Verification:* You reach a Linux shell prompt (`user@host:~$`) and package upgrades finish cleanly.

### Everyday Commands & Workflow Tips

* **Check versions and status:** Run `wsl -l -v` in PowerShell to confirm your distribution is running on **WSL 2**.
* **Switch default distro:** Use `wsl -s <DistroName>` (for example, `wsl -s Debian`).
* **Keep project files inside Linux:** Store code in your Linux home directory (accessed from Windows via `\\wsl$` or `\\wsl.localhost\`) rather than `/mnt/c/Users/...` for much better I/O performance.
* **Editor & terminal integration:** Open a WSL project folder in VS Code by running `code .` from inside the Linux directory, and use **Windows Terminal** for tabs and panes.
* **C++ / VS Code note:** If you use WSL for C++ development in Visual Studio Code, configure your kit/compiler paths inside the WSL remote window so IntelliSense resolves Linux headers cleanly.

---

## when we need WSL
You need **WSL (Windows Subsystem for Linux)** when you are on Windows but need a real Linux environment, tools, or workflows without dual-booting or running a full virtual machine.

### Common Reasons to Use WSL

* **Web, backend, and cloud development:** Most production servers run Linux. Using WSL lets you develop and test with the same shell (`bash`), package managers (`apt`), and runtimes (Node.js, Python, Docker, Go, Rust) that your app will use in production.
* **C/C++ development on Linux toolchains:** Since you use VS Code for C++, WSL makes it straightforward to compile with `g++`/`clang`, use `make`/`cmake`, and debug with `gdb` against native Linux headers without dealing with Windows-specific setups like MinGW or Cygwin.
* **Docker and containers:** Docker Desktop on Windows uses WSL 2 as its backend to run Linux containers quickly and efficiently.
* **Command-line tools and scripting:** If tutorials, open-source projects, or work scripts assume Unix commands (`grep`, `awk`, `sed`, `ssh`, `rsync`, `cron`, `tmux`), they run natively in WSL instead of needing Windows workarounds.
* **AI/ML and data science:** Many Python libraries, CUDA setups, and open-source ML repos are built for Linux first and install with far fewer dependency errors inside WSL.
* **Learning Linux:** It is a safe, lightweight way to practice Linux administration and command-line skills right inside Windows.

### When You *Don't* Need WSL

* You only build **Windows-native desktop apps** (WPF, WinUI, .NET Framework, Unreal/Unity Windows builds).
* You only need standard productivity apps, gaming, or basic scripting in PowerShell.
* You have a specific tool that requires **native Linux kernel/hardware access** not supported by WSL (rare for everyday coding, though specialized kernel module work or certain USB devices may still call for a full VM or dual-boot).

---

## Installation notes
1. use `wsl --install --web-download -d Ubuntu` but failed with fatal issues.
2. only the Git bash can display the correct prompt in proper encoding char
3. use `wsl --install --no-distribution` to fix the issue
    - This command installs WSL only. It sets up the core Windows Subsystem for Linux platform and kernel without automatically downloading Ubuntu (the default distribution).
4. use `wsl --install --web-download -d Ubuntu` again to install WSL
5. Often used commands
    - wsl -l -v
        - The command wsl -l -v (short for wsl --list --verbose) lists all Windows Subsystem for Linux (WSL) distributions installed on your Windows machine, along with their current running state and WSL version.
    - lsb_release -a (in WSL)
        - check the ubuntu version
6. install compiler package and cmake
    - sudo apt install -y build-essential
    - sudo apt install -y cmake ninja-build
        - note: plus Ninja if you want faster builds

---

## Other Common Follow-Up Commands
- Set a default distro: wsl --set-default Ubuntu
- Upgrade/convert a distro to WSL 2: wsl --set-version <DistroName> 2
- Stop a running distro: wsl --terminate <DistroName>
- Shut down all WSL instances and the lightweight VM: wsl --shutdown
