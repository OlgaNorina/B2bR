*This project has been created as part of the 42 curriculum by **onorina***
# Born2beRoot

## Description
This project focuses on setting up the first server as part of the School 42 curriculum.

### Defense Terminology & Comparisons

#### 🖥️ Virtualization & Operating Systems (Виртуализация и ОС)
<details>
  
| Term / Comparison | Simple English Definition | Описание на русском |
| :--- | :--- | :--- |
| **VirtualBox** | A free tool (hypervisor) that lets you run another operating system (like Linux) inside your current computer. | Бесплатная программа (гипервизор), которая позволяет запускать одну ОС (например, Linux) внутри вашей текущей системы. |
| **UTM** | A lightweight tool similar to VirtualBox, but made specifically for Apple Silicon (M1/M2/M3) Mac computers. | Легковесный аналог VirtualBox, созданный специально для эффективной работы на компьютерах Mac с процессорами Apple Silicon (M-серия). |
| **VirtualBox vs UTM** | VirtualBox is ideal for Intel/AMD computers (Windows, Linux, older Macs), while UTM is the best choice for newer Apple Silicon Macs due to native support. | VirtualBox идеален для ПК на Intel/AMD (Windows, Linux, старые Mac), в то время как UTM — лучший выбор для новых Mac на чипах Apple Silicon благодаря их нативной поддержке. |
| **Debian** | A very stable and reliable Linux operating system. It uses `.deb` packages and is famous for its strict open-source philosophy. | Очень стабильная и надежная ОС Linux. Использует пакеты `.deb` и известна своей строгой философией открытого ПО. |
| **Rocky Linux** | A stable, enterprise-grade Linux system. It was created to replace CentOS and is fully compatible with Red Hat Enterprise Linux (RHEL). | Стабильная корпоративная ОС Linux. Создана на замену CentOS и полностью совместима с Red Hat (RHEL). |
| **Debian vs Rocky Linux** | **Debian** is community-driven, uses `apt`, and values stability. **Rocky Linux** is enterprise-focused, uses `dnf`/`rpm`, and mimics commercial Red Hat systems. | **Debian** создается сообществом, использует `apt` и ценит стабильность. **Rocky Linux** ориентирован на бизнес, использует `dnf`/`rpm` и копирует коммерческую систему Red Hat. |
| **Red Hat (RHEL)** | Red Hat Enterprise Linux. A commercial, highly secure, and stable Linux operating system built for big businesses and servers. | Коммерческая, высокобезопасная и стабильная ОС Linux, созданная для крупного бизнеса и серверов. |
| **CentOS** | A free, community-supported Linux version that was identical to Red Hat. It was discontinued and replaced by newer systems like Rocky Linux. | Бесплатная версия Linux, которая была полной копией Red Hat. Проект закрыли, и его заменили новые системы, такие как Rocky Linux. |
  
</details>

#### 🛡️ Security & Access Control (Безопасность и контроль доступа)
<details>

| Term / Comparison | Simple English Definition | Описание на русском |
| :--- | :--- | :--- |
| **SELinux** | A powerful Linux security system developed by the NSA. It controls exactly what processes and users can access on a very deep level. | Мощная система безопасности Linux, разработанная АНБ. Контролирует доступ процессов и пользователей на очень глубоком уровне. |
| **AppArmor** | A user-friendly security system for Linux. It protects the system by restricting what specific programs can do using easy-to-read profiles. | Простая система безопасности для Linux. Защищает систему, ограничивая действия конкретных программ с помощью понятных профилей. |
| **AppArmor vs SELinux** | **AppArmor** is easier to use and relies on path names to block programs. **SELinux** is much more secure but complex, using special security tags (labels) attached to files. | **AppArmor** проще и блокирует программы на основе путей к файлам. **SELinux** намного безопаснее, но сложнее, так как использует специальные метки безопасности для каждого файла. |
| **sudo** | "Superuser Do". A command that gives a regular user temporary administrator rights (root privileges) to run critical commands. | "Superuser Do" (выполнить суперпользователем). Команда, дающая обычному пользователю права администратора (root) для выполнения важных настроек. |

</details>

#### 🔌 Network & Firewalls (Сеть и фаерволы)
<details>

| Term / Comparison | Simple English Definition | Описание на русском |
| :--- | :--- | :--- |
| **Port** | A virtual slot or door used by network protocols to identify which specific application or service should receive incoming data. | Виртуальная дверь (слот), используемая сетевыми протоколами, чтобы понять, какое именно приложение или служба должны получить входящие данные. |
| **Network traffic** | The data moving across a network at any given time, including files, website requests, and remote commands. | Данные, которые перемещаются по сети в любой момент времени, включая файлы, запросы к сайтам и удаленные команды. |
| **SSH** | Secure Shell. A secure, encrypted way to connect to and control your server from a remote computer. | Безопасный зашифрованный протокол для удаленного подключения к серверу и управления им с другого компьютера. |
| **Port 4242** | A custom communication port used in 42 school projects instead of the default SSH port (22) to practice server security configuration. | Кастомный порт, используемый в проектах 42 вместо стандартного SSH-порта (22) для практики настройки безопасности. |
| **UFW firewall** | Uncomplicated Firewall. A simple, easy-to-use tool to block or allow network traffic (default on Ubuntu/Debian). | Простой и понятный инструмент для блокировки или разрешения сетевого трафика (встроен по умолчанию в Ubuntu/Debian). |
| **firewalld** | A dynamic firewall tool used by default in Rocky/RHEL systems. It manages network traffic using "zones". | Динамический фаервол, используемый по умолчанию в системах Rocky/RHEL. Управляет трафиком с помощью разделения на "зоны". |
| **UFW vs firewalld** | **UFW** is simple, static, and perfect for basic setups. **firewalld** is more advanced, supports dynamic updates without restarting, and uses "zones". | **UFW** — простой, статический, идеален для базы. **firewalld** — продвинутый, поддерживает обновление правил без перезапуска и делит сеть на зоны. |

</details>

#### 📦 Package Management (Управление пакетами)
<details>

| Term | Simple English Definition | Описание на русском |
| :--- | :--- | :--- |
| **apt** | The standard command-line tool in Debian to install, update, and remove software packages. | Стандартная консольная утилита в Debian для установки, обновления и удаления программ (пакетов). |
| **aptitude** | An advanced version of `apt` that includes a visual text interface and is much better at solving software conflicts. | Продвинутая версия `apt`, которая имеет псевдографический интерфейс и гораздо лучше решает конфликты зависимостей программ. |

</details>

#### 💾 Storage Management (Управление дисками)
<details>

| Term | Simple English Definition | Описание на русском |
| :--- | :--- | :--- |
| **LVM** | Logical Volume Management. A tool that lets you group physical hard drives into flexible "virtual" partitions that can be easily resized. | Технология управления дисками. Позволяет объединять физические накопители в гибкие "виртуальные" разделы, размер которых можно легко менять на лету. |

</details>


## Instructions / Design

### 📚 Structure
1. 🛠️ **Virtual Machine Setup** - Installing VirtualBox and setting up your VM
1. 🌀 **Debian Installation** - Complete OS installation with proper partitioning
1. ⚙️ **System Configuration** - SSH, firewall, users, and security policies
1. 🧾 **Monitoring** - Creating and scheduling monitoring scripts
1. ✅ **Evaluation Preparation** - Commands and answers for peer evaluation
---
### Step 1 📥 PREREQUISITES

The following software was pre-installed and configured on the host machine to develop this project:

* **Virtualization Software (Choose one based on your OS):**
  * [Download VirtualBox](https://virtualbox.org) — Recommended for Windows, Linux, and Intel-based Macs.
* **Operating System Image:**
  * [Download Debian 12.5.0 Netinst ISO (amd64)](https://debian.org) — The lightweight, official installer used to set up the server from scratch.
---
### Stp 2 💻 VIRTUAL MACHINE
#### Creating the Virtual Machine
  #### 📌 Subject
    
  <details>
      
  * _An SSH service must be running on port 4242 in your virtual machine. For security reasons, it must not be possible to connect using SSH as root._ 
  * _The use of SSH will be tested during the defense by setting up a new account. You must therefore understand how it works._
  * _You have to configure your operating system with the UFW firewall (or firewalld for Rocky) firewall and leave only port 4242 open in your virtual machine._
  * _The example shows arbitrary disk sizes. You need to determine the appropriate size for each partition to ensure proper operation while avoiding unnecessary disk usage._
  * _Your firewall must be active when you launch your virtual machine._
      
  </details>

#### Recommended VM Hardware Allocation

When creating the Virtual Machine in VirtualBox / UTM, use the following resource allocation:

* **RAM (ОЗУ):** **1024 MB (1 GB)** — Plenty for a headless Linux server running background scripts. (Do not allocate more than 2048 MB unless doing heavy tasks).
* **CPU (Процессор):** **1 vCPU** — A single virtual core is more than enough for system administration tasks and light services.
* **Storage (Диск):** **8 GB** (VDI / Dynamic Allocation) — Plenty of space to easily fit the required encrypted LVM partition scheme for the mandatory part without wasting host storage. _Достаточно места для удобного размещения необходимой схемы зашифрованных разделов LVM для обязательной части без лишнего расхода памяти хоста._
  * 💾 **Mandatory LVM Partition Scheme (8 GB Disk)**
    <details>
    The drive is partitioned strictly according to the mandatory requirements using Encrypted LVM:
    
    * **/boot** — **≈500 MB** *(Standard Partition / Non-Encrypted)*
      * Stores the Linux kernel and bootloader files. It must remain unencrypted so the system can boot and ask for the decryption password.
      * *Хранит ядро Linux и файлы загрузчика. Остается незашифрованным, чтобы система могла запуститься и запросить пароль.*
    * **/root** — **≈3 GB** *(Logical Volume / Encrypted)*
      * The main system partition. It automatically includes directories like `/var` (and `/var/log/sudo/`), `/tmp`, sharing this volume's total capacity.
      * *Главный системный раздел. Автоматически включает в себя папки `/var` (включая логи sudo), `/tmp`, которые делят между собой это пространство.*
    * **/home** — **≈4 GB** *(Logical Volume / Encrypted)*
      * Secure isolated space for personal user data and configurations.
      * *Изолированное безопасное пространство для личных данных пользователей.*
    * **swap** — **≈1 GB** *(Logical Volume / Encrypted)*
      * Virtual memory partition used as an extension when physical RAM is fully utilized.
      * *Раздел виртуальной памяти, используемый при нехватке физической ОЗУ.*

        **Verify Partition Setup**
        ``` 
        lsblk
        ```
        Expected output:
          ```     
              NAME                    MAJ:MIN RM  SIZE RO TYPE  MOUNTPOINT
          sda                       8:0    0    8G  0 disk
          ├─sda1                    8:1    0  463M  0 part  /boot
          ├─sda2                    8:2    0    1K  0 part
          └─sda5                    8:5    0  7.5G  0 part
            └─sda5_crypt          254:0    0  7.5G  0 crypt
              ├─onorina--vg-root     254:1    0  2.6G  0 lvm   /
              ├─onorina--vg-swap     254:2    0  928M  0 lvm   [SWAP]
              ├─onorina--vg-home     254:3    0  3.5G  0 lvm   /home
          ```
    </details>
* **Disk type:** VDI (VirtualBox Disk Image).
* **Network (Сеть):** **NAT with Port Forwarding** — Essential for connecting from your host terminal to the guest VM via SSH (`Host Port: 4241` -> `Guest Port: 4242`).

#### Attaching ISO to VirtualBox
* **Select ISO:** Choose the downloaded ISO file.
---
### Step 3 🛠️ VIRTUAL BOX
#### Installing VirtualBox

  #### 📌 Subject
  
  <details>
    
  * The hostname of your virtual machine must be your login ending with 42 (e.g., wil42). You will have to modify this hostname during your peer review.
  * You have to implement a strong password policy.  
  
  </details>
  
The most important part:
* **Set the hostname**, which must be the login followed by 42 (*onorina42*).
* **Domain name**: This section should be left blank since the subject doesn't require it.
* **Full name for the new user**: A new user that isn't the root user (*onorina*).
* **Username**: A new user that isn't the root user, and the name for that user must be the student login (*onorina*).
* **Partitioning method**: Guided - use entire disk and set up encrypted LVM (*To fulfill the subject requirement "You must encrypt at least two partitions using LVM"*)
* **Choose software to install**: Nothing
* **GRUB Bootloader:** Installed directly to the primary drive (`/dev/sda`). *Required to allow the system to boot standalone and trigger the LUKS decryption screen. (загрузчик GRUB — маленькая программа, которая «оживляет» сервер при включении)*
---
### Step 4 📦 SUDO
#### Installing sudo

  #### 📌 Subject
  
  <details>
    
  * You have to install and configure sudo following strict rules.
  
  </details>
  
1. Switch to root user
```
su
```
2. Install sudo package
```
apt install sudo
```
3. Reboot the system
```
sudo reboot
```
4. Verify the sudo installation
```
sudo -V
```
---
### Step 5 🧑‍💻 USER and GROUP
#### Creating a user and a group

  #### 📌 Subject
  
  <details>
    
  * In addition to the root user, a user with your login as the username has to be present.
  * This user has to belong to the user42 and sudo groups.
  * During your peer review, you will have to create a new user and assign it to a group.
  
  </details>
  
1. Create a new user
```
sudo adduser <login>
```
2. Create a new group
```
sudo addgroup user42
```
3. Add a user to a specific group (general command)
```
sudo adduser <username> <groupname>
```
4. Add a neu user to the user42 group
```
sudo adduser gemartin user42
```
5. Add a new user to the sudo group for admin privileges
```
sudo adduser gemartin sudo
```
6. Verify group memberships and users
```
getent group sudo user42
```
---
### Step 6 📶 SECURE SHELL

#### Installing & configuring SSH

SSH: The acronym SSH stands for "Secure Shell." The SSH protocol was designed as a secure alternative to unsecured remote shell protocols. It utilizes a client-server paradigm, in which clients and servers communicate via a secure channel.

1. Update the system
```
sudo apt update
```
2. Install OpenSSH server
```
sudo apt install openssh-server
```
3. Verify installation
```
sudo service ssh status
```
You should see Active (running) to confirm it's working properly.

### Configuring SSH
1. Edit the SSH configuration file _sshd_config_
```
su
nano /etc/ssh/sshd_config
```
2. Modify the configuration
```
Find: #Port 22
Change to: Port 4242
```
3. Disable root login via SSH
```
Find: #PermitRootLogin prohibit-password
Change to: PermitRootLogin no
```
4. Edit the SSH configuration file _ssh_config_
```
nano /etc/ssh/ssh_config
```
5. Modify the configuration
```
#Port 22 -> Port 4242
```
6. Restart the ssh server
```
sudo service ssh restart
```
7. Check
```
sudo service ssh status
```
### Port
1. Close the machine and go to settings
2. Add the 4242 port to host and client.

_Sometimes a connection issue can occur if the ports are the same. It would be better if they are different, like 4241 : 4242_

3. To connect via SSH from the machine to the virtual machine, use the command
```
ssh <user>@localhost -p 4241
```
---
### Step 7 🔥 FIREWALL
#### Installing & configuring UFW
1. Install UFW package
```
sudo apt install ufw
```
2. Enable the firewall
```
sudo ufw enable
```
3. Allow a port to firewall
```
sudo ufw allow 4242
```
4. Check
```
sudo ufw status
```
### Step 8 SUDO POLICIES

---
### Step ? 💻 MONITORING

#### System Monitoring Script Commands
<details>

| Command / Script | Description (EN) | Описание (RU) |
| :--- | :--- | :--- |
| `uname -a` | Displays full system architecture and kernel information. | Выводит полную информацию об архитектуре и ядре системы. |
| `grep "physical id" /proc/cpuinfo \| wc -l` | Counts the number of physical CPU cores. | Считает количество физических ядер процессора. |
| `grep processor /proc/cpuinfo \| wc -l` | Counts the number of virtual (logical) CPU cores. | Считает количество виртуальных (логических) ядер процессора. |
| `free --mega \| awk '$1 == "Mem:" {print $3}'` | Gets the amount of currently used RAM in megabytes. | Получает объем занятой оперативной памяти в мегабайтах. |
| `free --mega \| awk '$1 == "Mem:" {print $2}'` | Gets the total amount of RAM in megabytes. | Получает общий объем оперативной памяти в мегабайтах. |
| `free --mega \| awk '$1 == "Mem:" {printf("(%.2f%%)\n", $3/$2*100)}'` | Calculates the percentage of used RAM. | Вычисляет процент занятой оперативной памяти. |
| `df -m \| grep "/dev/" \| grep -v "/boot" \| awk '{use += $3} {total += $2} END {printf("(%d%%)\n"), use/total*100}'` | Calculates the percentage of used disk memory (excluding boot partitions). | Вычисляет процент занятой памяти на диске (исключая загрузочные разделы). |
| `vmstat 1 4 \| tail -1 \| awk '{print $15}'` | Retrieves idle CPU time to help calculate current CPU usage. | Получает время простоя процессора для последующего расчета его загрузки. |
| `who -b \| awk '$1 == "system" {print $3 " " $4}'` | Shows the exact date and time of the last system reboot. | Показывает точную дату и время последней перезагрузки системы. |
| `if [ $(lsblk \| grep "lvm" \| wc -l) -gt 0 ]; then echo yes; else echo no; fi` | Checks if Logical Volume Management (LVM) is active. | Проверяет, активен ли менеджер логических томов (LVM). |
| `ss -ta \| grep ESTAB \| wc -l` | Counts the number of active established TCP connections. | Считает количество активных установленных TCP-соединений. |
| `users \| wc -w` | Counts the total number of currently logged-in users. | Считает количество пользователей, вошедших в систему в данный момент. |
| `hostname -I` | Retrieves the host IP addresses. | Получает IP-адреса хоста. |
| `ip link \| grep "link/ether" \| awk '{print $2}'` | Extracts the MAC address of the network interface. | Извлекает MAC-адрес сетевого интерфейса. |
| `journalctl _COMM=sudo \| grep COMMAND \| wc -l` | Counts the total number of commands executed via sudo. | Считает общее количество команд, выполненных через sudo. |

```
       Pattern (Row Filter)                   Action (What to do with the matched row)
 ┌─────────────┴─────────────┐      ┌───────────────────────────────┴───────────────────────────────┐
      $1   ==   "Mem:"              { printf("%s/%sMB (%.2f%%)\n", $3, $2, $3/$2*100) }
      ▲         ▲                     ▲                            ▲   ▲   ▲
   Column   Equality               Function                     Column Variables
     #1      Check               to format text              (#3 Used, #2 Total, & Math)

```
</details>
---

### ⏰ CRONE
#### Schedule with Cron
  #### 📌 Subject
  <details>
  _Your script must always be able to display the following information:
    
  * The architecture of your operating system and its kernel version.
  * The number of physical processors.
  * The number of virtual processors.
  * The currently available RAM on your server and its utilization rate as a percentage.
  * The currently available storage on your server and its utilization rate as a percentage.
  * The current CPU utilization rate as a percentage.
  * The date and time of the last reboot.
  * Whether LVM is active or not.
  * The number of active connections.
  * The number of users using the server.
  * The IPv4 address of your server and its MAC (Media Access Control) address.
  * The number of commands executed with the sudo program.
    
  During your peer review, you will be asked to explain how this script works. You will also have to interrupt it without modifying it. Take a look at cron._
    
  </details>

Runt in command-line:
```
sudo crontab -e
```
Add this line to run every 10 minutes:
``` 
*/10 * * * * /path_to/monitoring.sh
```
```
┌───────────── minute (0 - 59)
│ ┌───────────── hour (0 - 23)
│ │ ┌───────────── day of month (1 - 31)
│ │ │ ┌───────────── month (1 - 12)
│ │ │ │ ┌───────────── day of week (0 - 6) (Sunday=0)
│ │ │ │ │
* * * * * command
```

```
# Temporarily disable without deleting:
sudo systemctl stop cron

# Start
sudo systemctl start cron

# Check status
sudo systemctl status cron
```
---
### 🛠️ Useful Commands Cheatsheet
```
# ── System Info ─────────────────────────────
uname -a                        # OS architecture info
hostname -I                     # IP address
cat /etc/os-release             # OS version

# ── Users & Groups ──────────────────────────
id <user>                       # User UID/GID/groups
getent passwd                   # All users
getent group                    # All groups
sudo chage -l <user>            # Password expiry info

# ── Services ────────────────────────────────
sudo systemctl status <service>
sudo systemctl enable <service>
sudo systemctl restart <service>

# ── Firewall ────────────────────────────────
sudo ufw status verbose
sudo ufw allow <port>

# ── Network ─────────────────────────────────
ss -tuln                        # Listening ports
ip a                            # Network interfaces

# ── Cron ────────────────────────────────────
sudo crontab -l                 # List cron jobs
sudo crontab -e                 # Edit cron jobs

# ── Disk ────────────────────────────────────
lsblk                           # Disk layout
df -h                           # Disk usage
free -h                         # RAM usage
```

### 📌 Evaluation. Useful Commands

Check that the signature contained in "signature.txt" is identical to ".vdi":
```
diff signature.txt <(sha256sum path_to/Born2beroot.vdi)
```
**Befor starting the VM create a cold snapshot**


## Resource
1. [Born2BeRoot Guide](https://gitbook.io) — Comprehensive Born2BeRoot guide for system administration and virtualization.
2. [GNU Awk User's Guide](https://www.gnu.org/software/gawk/manual/gawk.html) — The official fundamental guide to the AWK language from the GNU Project.
3. [Linux Man Page: free](https://man7.org) — The official manual for the `free` utility, describing the output of RAM parameters and display flags (e.g. `--mega`).
4. [Debian — The Universal Operating System](https://www.debian.org/). (2026). Software in the Public Interest, Inc.
   * [pam_pwquality(8) — libpam-pwquality — Debian testing — Debian Manpages](https://manpages.debian.org/testing/libpam-pwquality/pam_pwquality.8.en.html). (2026). Retrieved December 2, 2026.

