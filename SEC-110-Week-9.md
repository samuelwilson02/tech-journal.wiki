# Week 9 - Intro to VMs and Kali Linux
## Virtual Machines
* **Virtual Machine (VM)** - digital replica of a computer that runs inside another computer (the host)
* allows us to run multiple OSs on one computer
* safe environment to test software and security vulnerabilities without affecting the host
* **Hypervisor** - software that allows the host machine to create and run VMs
  * VMware, Proxmox, VirtualBox
  * requires resources from the host computer

***

## Operating Systems
* **Operating System** - software that manages the resources running on a computer (memory, processes, software, hardware)
* users interact through a **GUI** or **CLI**
  * anything can be done in both
  * GUI is point and click, CLI is command based
* **Common OSs** - Windows, Linux, macOS, Android, iOS, ChromeOS

### Linux
* OS designed by Linus Torvalds
* open source, no entry cost
* different versions for different purposes, known as **distributions**, each contains different software based on the user's needs

### Kali Linux
* Debian-based distribution focused on advanced penetration testing
* hundreds of tools, configs, and scripts
* most preferred distribution for cybersecurity

***

## Kali Commands
| **Command** | **What it does** |
| :--- | :--- |
| pwd | displays the current directory |
| cd | changes the current directory |
| ls | displays all files in the current directory |
| mkdir | makes a folder |
| touch | creates a file without opening a text editor |
| mv | moves a file to a specified location |
| cp | copies a file to a new location/name |
| rm | deletes a file or directory |
| cat | prints out the text in a given file |
| whoami | shows the user that's logged in |
| clear | clears the terminal screen |
| sudo | runs a command with admin permissions |
* **sudo** (superuser do) - executes a command with elevated privilege
  * required for more powerful commands (like systemctl)
  * users must be given access to sudo

***

## Scripting
* **Scripting** - writing a set of instructions/commands that a computer can follow automatically
* used to automate repetitive tasks, manage files, or connect different programs
* scripts need to be made executable to run → **chmod** (change mode)

### File permissions
* **none** - permission not granted
* **execute** - user can run the file
* **write** - user can edit the file
* **read** - user can access the file

***

## Scripting Languages
* **Python** - one of the most compatible scripting languages
  * as long as Python is installed, a Python program can be run → write one program, run it on any computer
  * lots of uses - file manipulation, data processing, interacting with other software
  * .py file extension, huge range of libraries
* **Bash** (Bourne Again Shell) - command shell for Linux/Unix systems
  * lets users communicate with their computer and write scripts
* **PowerShell** - powerful and flexible command shell and scripting language
  * built into Windows, used for system admin and streamlining
  * built on the .NET framework, works with objects
  * Windows uses both CMD and PowerShell, older systems can't use PowerShell so CMD is used instead
  * PowerShell works with Active Directory
* **JavaScript** - used to add interaction to web pages
  * works with HTML and CSS
  * makes web pages interactive and reactive to users
