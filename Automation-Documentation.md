# Automation 
I'm quite new to programming, but aside from needing to understand how computers work, the main focus that I had when I got in was making my job faster and more efficient. Automation is basically that. I started looking up different ways of doing it, here's all the things I that learnt. 

Assuming we all know that automation is just making a machine do a certain task, some different questions came up while working on all this. 
- What should I automate?
- How do I automate it? 
- Is it worth it? 

To briefly answer the following questions here's a TL;DR:
1. Anything that is done more than once that takes a substantial amount of time. 
2. Using Bash scripts, Powershell or Ansible.
3. Depends, but generally yes.

These were my main objectives to automate:
- My MacBook Pro and Windows PC setups, since I like clean installing operating systems but without the hustle of backups.
- Server and virtual machine deployment, since I run my home server and like to try Linux "distros".
- Deployment of application using Github actions and general shortcuts.

## System set-up concept

Using Ansible is probably the best thing you can do if you're using macOS or Linux. It can be done in Windows as well, but it's much more difficult than using a Powershell script, which we will also look at. 

When setting up a new system, these are the main sections you should focus on. 
- Installing programs. 
- Configuration files.
- Current working projects.

For **installing programs**, I'm a firm believer in the use of package managers. Every operating system has one or many and speeds up the process of installing programs so much more. No more .exe, .msi, .pkg, .dmg or .deb files. No extra trash. Easily updatable with a single command. Aside from updating your system, this should be your first task generally speaking. 
- Linux: apt, dnf, pacman
- macOS: homebrew 
- Windows: chocolatey or Winget

For **configuration file**, you have a few options. Of course, you have the standard .dotfiles approach. You can download and stow your .dotfiles from GitHub. I found [this guide](https://www.jakewiesler.com/blog/managing-dotfiles) by Jack Wiesler that helps with this process tremendously. You might have some other config files that you want to keep but cannot install right away. I strongly encourage you to still have them in a GitHub repository. Not all system settings or config files can be automated, take into account what's possible and adapt to that.

Finally, I strongly advise you to follow a simple yet effective **organization system**. Notes, projects, photos or any type of file should be in its place. The easier you can make it, the better. Easily reproducible and scalable.

### Ansible

This is the tool that makes the most of it happen. It's based on Python an can be installed easily with `pip`. The main thing I want everyone to understand is the Ansible playbook structure. I'm by no means an expert, but I believe I've acquired some knowledge by practicing this. Nevertheless, take everything I say in this guide as a "hobbyist introduction" rather than a masterclass.  

Ansible is really rigid when it comes to structure. The main things you need to take into account are: roles, variables, playbooks, inventories and config files. Here's an example project structure with its explanation.

```css
my-ansible-project/
├── ansible.cfg
├── inventory/
│   ├── hosts
│   └── group_vars/
│       ├── all.yml
│       └── group1.yml
├── roles/
│   ├── packages/
│   │   └── tasks/
│   │       └── main.yml
│   ├── webserver/
│   │   └── tasks/
│   │       └── main.yml
│   └── ...
├── installation_playbook.yml
└── requirements.yml

```

- Config files: each project has a `ansible.cfg` file. These overwrites the main config file located in the `/etc/ansible` folder in your unix based system. Inside here, you specify the `defaults` parameter to add the roles and variable path. 

- Inventory: this is a `.ini` file normally, that specifies the IPs you are targeting. In simpler terms, the remote devices you want the playbook to be executed in. No use if you are using the playbook in the localhost. But if you are targeting your server, for example, here is where you write that IP address, the ssh user and password and any extra information you might require.

- Playbooks: These are the "programs" or instruction sets you execute. You create one per role and the a main one for all roles to execute. They're all instructions sets written in yaml.

- Roles: In essence, they're organized instruction pieces. Roles are just a way to manage your entire playbook without making a huge file. The main thing is that you reference those roles in your `installation-playbook.yml`. 

	- External roles: 3rd parties can also create roles and publish them in a place called [Ansible Galaxy](https://galaxy.ansible.com/ui/) . This is a community of people that also use Ansible and like to publish their automation for making other playbooks. To install these third party roles, Ansible needs a file called `requirements.yml`. Here, you write down the rules you need and install them. Read the Ansible manual for more information. 

- Variables: inside this yaml file, you can write and reference as many variables as you need. These also is required for the third party roles you've installed.

In essence, you create a role for each task you want. You write that task inside the role and the you reference it in the  `installation_playbook.yml` file. You specify the **where** in the `inventory.ini` and reference the playbook setting in the `ansible.cfg`. 

### Powershell

For Windows, Powershell scripts are the easiest and fastest. In my case, I don't know how to write Powershell. I told ChatGPT, Reddit and Stack-Overflow to write the code. It worked, nearly first try. The great thing is that because of the Windows user-base, it's very likely that someone has made the script you wanted previously. Just make sure that [Winget is installed](https://learn.microsoft.com/es-es/windows/package-manager/winget/) or [chocolatey] (https://chocolatey.org/) on your system before proceeding. Look at [my install script](https://github.com/43hershel/playbooks/blob/main/hershel_windows/hershel-setup.ps1) that also has a command that checks if Winget is installed. I've heard that depending on Windows 10 or 11, one will work better than the other. Try them both, and see what works for you.

### Extra

Up until now, I want this guide to be just an introduction. A sort of "mental schema" for you to get your mind into Ansible and the methods of automation. You can also look at bash scripts, Powertoys, Apple Shortcuts... the list goes on and on. I encourage you to get through my README file in the repository as well as the Ansible documentation from [RedHat](https://docs.ansible.com/) and [Jeff Geerling](https://ansible.jeffgeerling.com/). I will create guides explaining my macOS and Windows installs too. 

## Getting into macOS and Windows

### maverick: macOS Automation

This is an example of how to set up a macOS system according to my preferences. My main objectives, as I've mentioned, include:

- Installing my desired programs using a package manager (Homebrew).
- Configuring my development environment, which includes the terminal, IDE, and current projects.
- Customizing my dock and system settings.

For a step-by-step guide on how to set up this automation, please refer to the README file. However, let's discuss the project's structure.

Due to potential conflicts with dependencies and extra programs and shells, I prefer to start by installing the package manager and then switch the shell to Oh My Zsh. Afterward, we can execute the playbook.

The project is divided into various roles:

- `packages`: Installs packages from Homebrew.
- `app_store`: Installs App Store apps. To use this role, you must have the [MAS](https://formulae.brew.sh/formula/mas#default) package installed and be signed in to the App Store.
- `development`: Clones the main repositories I'm currently working on.
- `fonts`: Installs my favorite font, "JetBrains Mono."
- `group_vars = dock`: Rearranges the dock by removing pinned apps and placing the ones I prefer in order.

Here are some code snippets that demonstrate package installations:

```yaml
- name: Installing MAS 
  community.general.homebrew:
    name: mas
    state: present    
```

```yaml
- name: Installing Brave Browser
  community.general.homebrew_cask:
    name: brave-browser
    state: present  
```

The main difference between these two is the `homebrew`/`homebrew_cask` modifier. The cask keyword is used when the app has a GUI, as opposed to a terminal or a service.

```yaml
- name: Installing DaVinci Resolve 
  community.general.mas:
    id: 571213070
    state: present
```

The above block is used for installing apps from the App Store. It utilizes the community plugin from the MAS package installed with Homebrew. The main difference is that App Store apps have an id that provides a reference for MAS to download. It's a straightforward terminal app.

If you need more information about reordering dock items, please check the vars.yml file. There, you can specify the location of the installed app and its position in the dock. In the same file, you'll find the default dock items for macOS Sonoma. Keep in mind that the items listed in the dockitems_remove variable are language-sensitive; you can use the language of your choice, such as "en" for 'Contacts' or "es" for 'Contactos'. Please refer to the Jeff Geerling guide for this role. He was the creator of it. 

### hershel: windows automation setup 

Windows is even easier to automate. As I wrote down in the README file the following instructions are this. 

Instructions
1. Update your system.
2. Go to the Microsoft Store and search for winget --> Download the App Installer app.
3. Execute the script with right-click(note: the script also contains the download of two Linux ISOs, Fedora and NIX. Use CTRL + C to abort the process as shown in the install script)

The script checks if winget is installed and the proceeds to install the programs I wanted. Drivers are also included here, which is great. You can also download extra programs through commands too. The posibilities are nearly limitless. 

Aside from the installation script that you can more or less replicate easily with ChatGPT and maybe reading some documentation, if you're really paranoid about Windows telemetry and data collection, I strongly recommend the [Windows Winutil,by Chris Titus](https://github.com/ChrisTitusTech/winutil). For desabling extra Windows useless stuff it's really combiniant and it's just one Powershell command away. You can also do everything from that services too, but now that I have my script already set up, I gravitate towards just a "one-command install" rather than a Chris Titus' work. Nevertheless, he's work is absolutely outstanding, not only the Winutil. Do yourself a favor and check all his content out.

