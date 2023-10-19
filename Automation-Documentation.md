# Automation 
I'm quite new to programming, but aside from actual communication and the needing to understand how computers work, the main focus that I had when I got in was making my job faster and more efficient. Automation is basically that. I started looking up different ways of doing it, here's all the things I learnt. 

Assuming we all know that automation is just making a machine do a certain task, some different questions came up while working on all this. 
- What should I automate?
- How do I automate it? 
- Is it worth it? 

To briefly answer the following questions here's a TL;DR
1. Anything that is done more than once that takes a substancial amount of time. 
2. Using Bash scripts, Powershell or, in some cases, Ansible 
3. Depends, but generally yes 

These where my main concerns to automate 
- My Macbook Pro and Windows PC setups, since I like clean installing operating systems but without the hustle of backups .
- Server and virtual machine deployment, since I run my home server and like to try Linux variants.
- Deployment of application using Github actions and general shortcuts 

## System set-ups 

Using Ansible is probably the best thing you can do if you're using macOS or Linux. It can be done in Windows aswell but it's much more difficult than using a Powershell script that we will also look at. 

When setting up a new system these are the main sections you should focus at. 
- Installing programs 
- Configuration files
- Current projects 

For **installing programs**, I'm a firm believer of the use of package managers. Every operating system has one or many and speeds up the process of installing programs so much more. No more .exe, .msi, .pkg, .dmg or .deb files. No extra trash. Easily updatable with a single command. Aside from updating your system this, should be your first task generally. 
- Linux: apt, dnf, pacman
- macOS: homebrew 
- Windows: chocolatey or winget 

For **configuration file**, you have a few options. Of course you have the standard dotfiles approach. You can download and stow you .dotfiles from GitHub. I found [this guide](https://www.jakewiesler.com/blog/managing-dotfiles)  by Jack Wiesler that helps with that tremendously. You might have some other config files that you want to keep but cannot install right away. I strongly encourage you to still have them in GitHub repo. Not all system setting or config files can be automated, take into account what's possible and adapt with that.

Finally, for I strongly advice you to follow a simple yet effective **organization system**. Notes, projects, photos or any type of file should be in it's place. The easier you can make it, the better. Easily reproducible and scalable. 


### Ansible 

This is the tool that makes most of it happen. It's based on Python an can be installed easily with pip. The main thing I want everyone to understand is the ansible playbook structure. I'm by no means an expert but I believe I've acquired some knowledge but practicing this. 

Ansible is really rigid when it comes to structure. You can make it more or less however you want but "the ansible way". The main things you take into account should be: roles, variables, playbooks, inventories and config files. Here's an example project structure with it's examplanation. 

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

- Config files: each project has a `ansible.cfg` file. These overwrites the main config file located in the `/etc/ansible` folder in your computer. Inside here you specify the `defaults` parameter to add the roles and variables path. 
- Inventory file: this is a `.ini` file normally that specifies the IPs you are targeting. No need if you are executing the playbook in the localhost. But if you are targeting your server for example, here is where you write that IP address. 
- Playbooks: These are the programs you execute. You create one per role and the a main one for all roles to execute. It's just a set of instructions. They're all 
- Roles: In essence, their organized instruction pieces. Roles are just a way to manage your entire playbook without making a huge file. The main things is that you reference those roles in your installation playbook. 
	- External roles: 3rd parties can also create roles and publish them in a place called [Ansible Galaxy](https://galaxy.ansible.com/ui/). This is a community of people also use ansible and like publish their automation for making other playbooks. To install these thrid party roles, ansibles need a file called the `requirements.yml` file. Here you write down the roles you need and install them. 
- Variables: inside this yaml file, you can write and reference as many variables as you need. These also is required from the third party roles you installed.

In essence, you create a role for each task you want. You write that task inside the role and the you reference it in the  `installation_playbook.yml` file. You specify the **where** in the `inventory.ini` and reference the playbook setting in the `ansible.cfg`. 

### Powershell

For Windows, Powershell scripts are the easiest and fastest. In this case, I don't know Powershell. I told ChatGPT, Reddit and Stack-Overflow to write the code. It worked, nearly first try. The great thing is that because of the Windows userbase, it's really probable that someone has made the script you want previously. Just make sure that [winget is installed](https://learn.microsoft.com/es-es/windows/package-manager/winget/) on your system before procceding. Look at [my install script](https://github.com/43hershel/playbooks/blob/main/hershel_windows/hershel-setup.ps1) that also has a command that checks if winget is installed.  