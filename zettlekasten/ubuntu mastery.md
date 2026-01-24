
- `journalctl` - views systemd logs (most modern way)
- `dmesg` - kernel messages (great for hardware issues)
- Log files live in /var/log (like /var/log/syslog, /var/log/auth.log, etc.)


system-level configs - .files


- **Troubleshooting experience** - You haven't had to fix broken systems, dig through logs, or recover from major issues
- **System-level knowledge** - File system hierarchy, how packages are actually managed, system configuration in /etc
- **Command-line fluency** - You know _of_ tools like grep/find but haven't built that muscle memory
- **No recovery experience** - Haven't dealt with boot issues, broken installations, or system rescue

Deliberately break a VM and practice fixing it
 
- Explore /etc configs - understand what services are doing
- Learn to read journalctl and dmesg fluently
- Practice recovery scenarios (boot issues, package conflicts)
- Maybe try Arch in a VM and do a manual installation

## Week 1-2: Command Line Mastery

**Project: Create a personal system monitoring script**

- Write a bash script that shows: disk usage, memory usage, top 5 CPU processes, system uptime
- Use commands like `df`, `free`, `ps`, `uptime`, and format the output nicely
- Make it executable and run it daily with a cron job
- **Bonus**: Pipe output through grep/awk to colorize or filter results

**Daily practice:**

- Use `grep` to search through your bash history: `history | grep "apt"`
- Find all files modified in the last 7 days: `find ~ -mtime -7`
- Chain commands with pipes regularly

## Week 3-4: System Services & Logs

**Project: Set up a local web server**

- Install nginx or Apache
- Configure a simple static website
- Make it start automatically on boot using systemctl
- Check logs in /var/log/nginx (or apache2) when things don't work
- **Challenge**: Set up virtual hosts for multiple sites

**Learning goals:**

- Get comfortable with `systemctl start/stop/enable/status`
- Read actual log files to troubleshoot issues
- Edit configs in /etc

## Week 5-6: File System & Permissions

**Project: Create a multi-user file sharing setup**

- Create multiple users on your system
- Set up shared directories with specific permissions
- Practice with `chmod`, `chown`, `chgrp`
- Understand umask and default permissions
- **Bonus**: Set up SSH keys for passwordless login between users

## Week 7-8: Break Things & Fix Them (VM Required)

**Project: Deliberate chaos engineering** Set up an Ubuntu VM and intentionally break it, then fix it:

1. **Scenario 1**: Remove a critical package and recover
    
    - Remove something like `network-manager` and restore networking manually
2. **Scenario 2**: Fill up disk space
    
    - Use `dd` to create large files until disk is full
    - Find what's using space with `du`, `df`, `ncdu`
3. **Scenario 3**: Break the display manager
    
    - Misconfigure your display manager, boot to TTY only
    - Fix it from command line
4. **Scenario 4**: Kernel panic recovery
    
    - Boot with wrong kernel parameters
    - Use GRUB to fix boot options

## Week 9-10: Self-Hosting Something Real

**Project: Choose one and fully set it up**

- **Nextcloud**: Personal cloud storage (teaches web servers, databases, PHP)
- **Pi-hole**: Network-wide ad blocker (teaches DNS, networking)
- **Jellyfin/Plex**: Media server (teaches file permissions, services)
- **Git server**: Self-hosted repos with Gitea (teaches reverse proxies)

This will force you to deal with:

- Multiple services working together
- Database setup and management
- Networking and firewall configuration
- Real troubleshooting when things inevitably break

## Week 11-12: Arch in a VM

**Project: Install Arch Linux manually**

- Follow the Arch installation guide step-by-step
- Partition disks yourself
- Install bootloader manually
- Configure everything from scratch
- Don't use archinstall script - do it the hard way

**Why this matters**: By the end, you'll understand what every part of the system does because _you_ put it there.

---

## Daily Habits to Build

- **Use `man` pages**: Instead of googling, read `man grep`, `man find`, etc.
- **Keep a learning journal**: Document problems you solve and commands you learn
- **Join communities**: r/linuxquestions, Linux Discord servers - lurk and learn from others' problems

---

**Start with Week 1-2 and let me know how it goes.** Don't rush - it's better to deeply understand one project than to skim through all of them.

Which project sounds most interesting to you to start with?