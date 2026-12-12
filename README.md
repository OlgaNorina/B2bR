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
### Step 2 💻 VIRTUAL MACHINE
  #### 📌 Subject
  <details>
      
  * _This project consists of setting up your first server by following specific rules._ 
  * _You must create at least 2 encrypted partitions using LVM. Below is an example of a possible partitioning._
  * _The example shows arbitrary disk sizes. You need to determine the appropriate size for each partition to ensure proper operation while avoiding unnecessary disk usage._
  * _During the defense, you will be asked a few questions about the operating system you chose. For instance, you should know the differences between aptitude and apt, or what SELinux or AppArmor is. In short, understand what you use!_
      
  </details>
  
#### Creating the Virtual Machine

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

#### Attaching ISO to VirtualBox
* **Select ISO:** Choose the downloaded ISO file.
---

### Step 3 🛠️ VIRTUAL BOX
  #### 📌 Subject
  
  <details>
    
  * _The hostname of your virtual machine must be your login ending with 42 (e.g., wil42). You will have to modify this hostname during your peer review._
  * _You have to implement a strong password policy._ 
  
  </details>
  
#### The most important part during installation
<details>
  
* **Set the hostname**, which must be the login followed by 42 (*onorina42*).
* **Domain name**: This section should be left blank since the subject doesn't require it.
* **Full name for the new user**: A new user that isn't the root user (*onorina*).
* **Username**: A new user that isn't the root user, and the name for that user must be the student login (*onorina*).
* **Partitioning method**: Guided - use entire disk and set up encrypted LVM (*To fulfill the subject requirement "You must encrypt at least two partitions using LVM"*)
* **Choose software to install**: Nothing
* **GRUB Bootloader:** Installed directly to the primary drive (`/dev/sda`). *Required to allow the system to boot standalone and trigger the LUKS decryption screen. (загрузчик GRUB — маленькая программа, которая «оживляет» сервер при включении)*

</details>
  
---

### Step 4 📦 SUDO
  #### 📌 Subject
  
  <details>
    
  * _You have to install and configure sudo following strict rules._
  
  </details>

#### Installing sudo
<details>

1. Switch to root user:
```
su
```
2. Install sudo package:
```
apt install sudo
```
3. Reboot the system:
```
sudo reboot
```
4. Verify the sudo installation:
```
sudo -V
```
</details>

---
### Step 5 🧑‍💻 USER and GROUP
  #### 📌 Subject
  
  <details>
    
  * _In addition to the root user, a user with your login as the username has to be present._
  * _This user has to belong to the user42 and sudo groups._
  * _During your peer review, you will have to create a new user and assign it to a group._
  
  </details>
  
#### Creating a user and a group
<details> 
  
1. Create a new user:
```
sudo adduser <login>
```
2. Create a new group:
```
sudo addgroup user42
```
3. Add a user to a specific group (general command):
```
sudo adduser <username> <groupname>
sudo adduser onorina user42
sudo adduser onorina sudo
```
4. Verify group memberships and users:
```
getent group sudo user42
```

</details>
  
---
### Step 6 📶 SECURE SHELL
  #### 📌 Subject
  
  <details>
    
  * _An SSH service must be running on port 4242 in your virtual machine. For security reasons, it must not be possible to connect using SSH as root._
  * _The use of SSH will be tested during the defense by setting up a new account. You must therefore understand how it works._

  </details>

#### Installing & configuring SSH
<details>
  
The acronym SSH stands for "Secure Shell." The SSH protocol was designed as a secure alternative to unsecured remote shell protocols. It utilizes a client-server paradigm, in which clients and servers communicate via a secure channel.

1. Update the system:
```
sudo apt update
```
2. Install OpenSSH server:
```
sudo apt install openssh-server
```
3. Verify installation:
```
sudo service ssh status
```
You should see Active (running) to confirm it's working properly.

4. Edit the SSH configuration file _/etc/ssh/sshd_config_:
```
Find: #Port 22
Change to: Port 4242
```
5. Disable root login via SSH:
```
Find: #PermitRootLogin prohibit-password
Change to: PermitRootLogin no
```
6. Edit the SSH configuration file _/etc/ssh/ssh_config_:
```
#Port 22 -> Port 4242
```
7. Restart the ssh server:
```
sudo service ssh restart
```
8. Check ssh status:
```
sudo service ssh status
```
</details>

#### Changing the port
<details>
  
1. Close the machine and go to settings.
2. Add the 4242 port to host and client.

❗ _Sometimes a connection issue can occur if the ports are the same. It would be better if they are different, like 4241 : 4242_

3. To connect via SSH from the machine to the virtual machine, use the command:
```
ssh <user>@localhost -p 4241
```

</details>

---
### Step 7 🔥 FIREWALL
  #### 📌 Subject
  
  <details>
    
  * _You have to configure your operating system with the UFW firewall (or firewalld for Rocky) firewall and leave only port 4242 open in your virtual machine._
  * _Your firewall must be active when you launch your virtual machine._

  </details>

#### Installing & configuring UFW

<details>
  
1. Install UFW package:
```
sudo apt install ufw
```
2. Enable the firewall:
```
sudo ufw enable
```
3. Allow a port to firewall:
```
sudo ufw allow 4242
```
4. Check ufw status:
```
sudo ufw status
```

</details>

---

### Step 8 🛡️ SUDO POLICIES
  #### 📌 Subject
  
  <details>
    
  * _You have to install and configure sudo following strict rules._
  * _Authentication using sudo has to be limited to 3 attempts in the event of an incorrect password._
  * _A custom message of your choice has to be displayed if an incorrect password is entered when using sudo._
  * _Each action performed with sudo has to be logged, including both inputs and outputs. The log file has to be saved in the /var/log/sudo/ folder._
  * _The TTY mode has to be enabled for security reasons._
  * _For security reasons, the paths that can be used by sudo must also be restricted. Example:_
  ```
  /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin
  ```
  
  </details>

#### Setting sudo policies
<details>

Begining with this section, we will create a file in /etc/sudoerd.d/ . The file will serve the purpouse of storing our sudo policy. 
1. Run the command:
```
touch /etc/sudoers.d/sudo_config
```
2. Create a directory for logging /var/log/:
```
mkdir /var/log/sudo
```
3. Edit /etc/sudoers.d/sudo_config:
```
Defaults  passwd_tries=3 # _Total tries for entering the sudo password._
Defaults  badpass_message="Mensaje de error personalizado" # _The message that will show when the password failed._
Defaults  logfile="/var/log/sudo/sudo_config" # _Path where will the sudo logs will be stored._
Defaults  log_input, log_output # _That will be logged._
Defaults  iolog_dir="/var/log/sudo" # _Directory where the session I/O logs will be saved._
Defaults  requiretty # _Requires sudo to be run from an interactive terminal (TTY). TTY stands for Teletypewriter. Defaults requiretty forces sudo to only run when a user is logged into an actual interactive terminal (a TTY), blocking automated scripts, cron jobs, or remote commands from running sudo without one._
Defaults  secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin" # _Trusted directories searched for sudo commands._
```
</details>

---
### Step 9 🔐 PASSWORD POLICIES
  #### 📌 Subject
  
  <details>
    
  * _Your password has to expire every 30 days._
  * _The minimum number of days between password changes must be set to 2._
  * _The user has to receive a warning message 7 days before their password expires._
  * _Your password must be at least 10 characters long. It must contain an uppercase letter, a lowercase letter, and a number. Also, it must not contain more than 3 consecutive identical characters._
  * _The password must not include the name of the user._
  * _The following rule does not apply to the root password: the password must contain at least 7 characters that were not part of the previous password._
  * _Of course, your root password has to comply with this policy._
  
  </details>
  
#### Setting password policies
<details>
  
1. Edit login definitions:
```
nano /etc/login.defs
```
2. Modify password parameters:
```
Change: PASS_MAX_DAYS 99999 → PASS_MAX_DAYS 30 # _Maximum number of days before password expires._
Change: PASS_MIN_DAYS 0 → PASS_MIN_DAYS 2 # _Minimum number of days before password can be changed._
PASS_WARN_AGE: _Number of days before password expiration to show warning._
```
3. Install password quality library:
```
sudo apt install libpam-pwquality
```
4. Edit PAM configuration /etc/pam.d/common-password (Below retry=3):
```
minlen=10 ucredit=-1 dcredit=-1 lcredit=-1 maxrepeat=3 reject_username enforce_for_root difok=7
```
* **minlen=10:** Requires passwords to be at least 10 characters long.
* **ucredit=-1:** Requires at least 1 uppercase letter (negative numbers set a minimum count; positive numbers set a maximum credit).
* **dcredit=-1:** Requires at least 1 digit (number).
* **lcredit=-1:** Requires at least 1 lowercase letter.
* **maxrepeat=3:** Blocks passwords with more than 3 consecutive identical characters (e.g., aaaa is rejected, aaa is allowed).
* **reject_username:** Rejects the password if it contains the user's username (in normal or reversed order).
* **enforce_for_root:** Forces the root user to follow these exact password rules instead of bypassing them.
* **difok=7:** Requires at least 7 characters in the new password to be different from the old password.

❗ _When root changes a password, the passwd utility does not prompt for the old password. Therefore, the pam_pwquality module has nothing to compare the new password against, and it automatically skips the difok=7 check for root, while strictly enforcing all other complexity rules._

</details>

---
### Step 10 💻 MONITORING
  #### 📌 Subject
  <details>
    
  _Your script must always be able to display the following information:_
    
  * _It must be written in bash._
  * _The architecture of your operating system and its kernel version._
  * _The number of physical processors._
  * _The number of virtual processors._
  * _The currently available RAM on your server and its utilization rate as a percentage._
  * _The currently available storage on your server and its utilization rate as a percentage._
  * _The current CPU utilization rate as a percentage._
  * _The date and time of the last reboot._
  * _Whether LVM is active or not._
  * _The number of active connections._
  * _The number of users using the server._
  * _The IPv4 address of your server and its MAC (Media Access Control) address._
  * _The number of commands executed with the sudo program._
    
  _During your peer review, you will be asked to explain how this script works. You will also have to interrupt it without modifying it. Take a look at cron._

  </details>
  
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

#### 🧩 Annotated ASCII Command Diagrams

1. **Memory Usage: (awk Pattern & Action)**
```
       Pattern (Row Filter)                   Action (What to do with the matched row)
 ┌─────────────┴─────────────┐      ┌───────────────────────────────┴───────────────────────────────┐
      $1   ==   "Mem:"              { printf("%s/%sMB (%.2f%%)\n", $3, $2, $3/$2*100) }
      ▲         ▲                     ▲                            ▲   ▲   ▲
   Column   Equality               Function                     Column Variables
     #1      Check               to format text              (#3 Used, #2 Total, & Math)
```
3. **Disk Usage (df + grep + awk with END block)**
```
   Disk info (MB)     Keep /dev/     Exclude /boot        Sum up columns               Final math after all rows
 ┌───────┴───────┐   ┌─────┴─────┐   ┌──────┴──────┐   ┌─────────┴─────────┐   ┌─────────────────┴─────────────────┐
      df -m        |  grep "/dev/" | grep -v "/boot" | awk '{u+=$3} {t+=$2}     END {printf("(%d%%)\n", u/t*100)}'
        ▲                  ▲                ▲               ▲        ▲           ▲
   Output in MB     Filter physical   Invert match     Add col #3  Add col #2  Runs ONCE after reading all lines
                       drives         (-v = exclude)    (Used)      (Total)
```
2. **CPU Load (vmstat + tail + awk)**
```
  System stats (4 samples, 1s apart)     Keep only the last line     Extract Idle CPU column
 ┌────────────────┴────────────────┐    ┌───────────┴───────────┐   ┌───────────┴───────────┐
            vmstat 1 4               |           tail -1          |       awk '{print $15}'
               ▲   ▲                                ▲                                  ▲
         1-second  4 iterations               Drops old averages                 Column #15 = 'id'
          delay    (1st is boot avg)          & keeps fresh sample              (Idle CPU percentage)
```
3. **LVM Status Check (if + lsblk + grep + wc)**
```
  Command Substitution ($(...)) runs inner pipeline first
 ┌───────────────────────────┴───────────────────────────┐
if [ $(lsblk | grep "lvm" | wc -l) -gt 0 ]; then echo yes; else echo no; fi
       ▲       ▲            ▲      ▲             ▲              ▲
   List block  Filter for   Count  Greater than  If count > 0   If count == 0
    devices    "lvm" type   lines    zero (?)     (LVM active)   (No LVM)
```
4. **Active TCP Connections & Sudo Logs (ss / journalctl + grep + wc)**
```
   List all TCP sockets        Keep only active sessions        Count matching lines
 ┌──────────┴──────────┐      ┌────────────┴────────────┐      ┌──────────┴──────────┐
         ss -ta            |          grep ESTAB            |           wc -l
          ▲ ▲                             ▲                               ▲
       TCP  All states           Filter "ESTABLISHED"               Line count =
    (-t)    (-a)                  (active connections)              # of connections
```
```
   Filter systemd journal by process       Keep only executed commands       Count lines
 ┌─────────────────┴─────────────────┐    ┌─────────────┴─────────────┐    ┌─────┴─────┐
       journalctl _COMM=sudo           |          grep COMMAND          |       wc -l
                     ▲                                  ▲                         ▲
         Only logs from 'sudo'              Ignores auth/session logs       Total sudo runs
```
5. **Network MAC Address (ip link + grep + awk)**
```
   Show network interfaces       Find hardware address line       Print 2nd word (MAC)
 ┌────────────┴────────────┐    ┌────────────┴────────────┐    ┌───────────┴───────────┐
          ip link            |       grep "link/ether"      |       awk '{print $2}'
             ▲                               ▲                                   ▲
    Layer-2 interface info           Matches Ethernet/MAC line         Col #1 is "link/ether",
                                     (ignores loopback 'lo')           Col #2 is "08:00:27:..."
```

</details>

---

### Step 11 ⏰ CRONE
  #### 📌 Subject
  <details>
    
  _At server startup, the script will display the information listed below on all terminals, and every 10 minutes (take a look at wall). The banner is optional. No errors should be displayed._

  </details>
  
#### Schedule with Cron
<details>

**crontab**: is a background process manager. The specified processes will be executed at the time you specify in the crontab file.
  
1. Run in command-line:
```
sudo crontab -e
```
2. Add this line to run every 10 minutes:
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

</details>

--- 

### Step 12 ✒️ Signature.txt
#### Preparing signature for evaluation
<details>

❗ _Since once you turn it on or modify something, the signature will change._
❗ _It is very important not to reopen the machine since the signature will be modified. For corrections, remember to clone the machine so you can turn it on without fear of changing the signature._

1. Go to the .vdi file path:
2. Run
```
shasum machinename.vdi
```
</details>

---

### ⚠️ Evaluation
<details>

❗ **Don't forget to clone the virtual machine**
  
**1. Check that the signature contained in "signature.txt" is identical to ".vdi":**
```
diff signature.txt <(sha256sum path_to/Born2beroot.vdi)
```
_**Befor starting the VM create a cold snapshot**_

ip route show | grep default | awk '{print $3}'

**2. Simple setup:**
```
# Check the Default Systemd Target
systemctl get-default
It should return _multi-user.target_

# Check for X11 / Wayland Display Packages:
dpkg -l | grep -E "xserver-xorg|wayland|gnome|kde|xfce"
It should return _Noting_

# Check Running Graphical Processes & Display Variable:
ps -e | grep -E "Xorg|X11|wayland|gdm|lightdm|sddm"
echo $DISPLAY
It should return _Nothing_

# Check UFW Firewall Status & Rules:
sudo ufw status numbered
sudo systemctl status ufw

# Check That the SSH Service Is Active & Enabled:
sudo systemctl status ssh

# Verify that the virtual machine is running Debian:
hostnamectl
cat /etc/os-release
```

**.3 Verify users and group:**
```
getent group sudo user42

# Check Password Expiration Defaults (/etc/login.defs):
grep -E "^PASS_MAX_DAYS|^PASS_MIN_DAYS|^PASS_WARN_AGE" /etc/login.defs

#Check Existing Users' Expiration Settings:
sudo chage -l onorina
sudo chage -l root

# Check Password Complexity Rules (pam_pwquality):
grep "pam_pwquality" /etc/pam.d/common-password
# or
cat /etc/pam.d/common-password
# and
cat /etc/login.defs

# Create a new user/group:**
sudo adduser testinguser
password: "EvalUser42"
sudo addgroup evaluating
sudo adduser testinguser evaluating
getent group evaluating
```

**4. Modify the hostname**
```
sudo hostnamectl set-hostname username42
sudo nano /etc/hosts
sudo reboot

# return back

sudo hostnamectl set-hostname onorina42
sudo nano /etc/hosts onorina42
sudo reboot
```

**5. View the partitions**
```
lsblk
```
<img width="503" height="163" alt="image" src="https://github.com/user-attachments/assets/fad18058-1b18-4c19-8040-69b99aa20dcf" />

**6. Check sudo**
```
sudo --version

sudo adduser testinguser sudo

sudo cat /etc/sudoers.d/sudo_config
```

**7. Check logs**
```
sudo ls -la /var/log/sudo/
sudo cat /var/log/sudo/sudo.log

# Check update

sudo ls
sudo cat /var/log/sudo/sudo.log
```

**8. Check UFW**
```
sudo ufw status
sudo ufw status numbered

sudo ufw allow 8080
sudo ufw delete allow 8080
```

**9. Check SSH**
```
# ssh status
sudo systemctl status ssh
grep "Port" /etc/ssh/sshd_config
grep "PermitRootLogin" /etc/ssh/sshd_config

# ssh connection for new user
ip route show | grep default | awk '{print $3}'
ssh testinguser@localhost -p 4241
ssh testinguser@ip -p 4241

# ssh connection for root
ssh root@localhost -p 4241
return "Permission denied"
```

**10. Check cron**
```
sudo crontab -e
sudo sh /root/monitoring.sh
sudo systemctl status cron

# Temporarily disable without deleting:
sudo systemctl stop cron
# Check status
sudo systemctl status cron
# Start
sudo systemctl start cron
# Check status
sudo systemctl status cron

# Disable cron befor reboot
sudo systemctl disable cron --now
sudo reboot
sudo systemctl status cron
# is should be Inactive
sudo systemctl enable cron --now
```
https://crontab.guru/


</details>

### 🛠️ Useful Commands Cheatsheet
<details>
  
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
getent group <groupname>
getent group sudo user42
sudo userdel -r <username>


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
</details>

---

## Resource
1. [Born2BeRoot Guide](https://gitbook.io) — Comprehensive Born2BeRoot guide for system administration and virtualization.
2. [GNU Awk User's Guide](https://www.gnu.org/software/gawk/manual/gawk.html) — The official fundamental guide to the AWK language from the GNU Project.
3. [Linux Man Page: free](https://man7.org) — The official manual for the `free` utility, describing the output of RAM parameters and display flags (e.g. `--mega`).
4. [Debian — The Universal Operating System](https://www.debian.org/). (2026). Software in the Public Interest, Inc.
   * [pam_pwquality(8) — libpam-pwquality — Debian testing — Debian Manpages](https://manpages.debian.org/testing/libpam-pwquality/pam_pwquality.8.en.html). (2026). Retrieved December 2, 2026.
5. [Sudoers Manual (`sudoers`)](https://sudo.ws) — Official technical reference for `sudo`'s security policy plugin, covering `/etc/sudoers` syntax, user specifications, event/I/O logging, and `Defaults` configuration options (such as `requiretty` and `iolog_dir`).
 6. [RHEL LVM Guide](https://redhat.com) — comprehensive official documentation on configuring and managing Logical Volumes.



