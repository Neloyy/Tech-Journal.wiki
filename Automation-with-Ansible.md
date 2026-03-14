# SYS265 Ansible Lab Wiki

## Installing Ansible on Controller
```bash
sudo apt update
sudo apt install ansible sshpass python3-paramiko
ansible --version
```

## Preparing Linux Hosts for Automation

### Sudoers Configuration
Created `/etc/sudoers.d/sys265` on controller, ansible01, and ansible02:
```
deployer    ALL=(ALL)    NOPASSWD: ALL
```
```bash
sudo chmod 0440 /etc/sudoers.d/sys265
```

### SSH Key Setup
As deployer on controller:
```bash
ssh-keygen -t rsa
ssh-copy-id deployer@10.0.5.91
ssh-copy-id deployer@10.0.5.92
eval $(ssh-agent)
ssh-add -t 14400
```

## Preparing Windows Hosts for Automation
From admin PowerShell on mgmt01 and wks01:
```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty -Path "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
netsh advfirewall firewall add rule name="SSH" protocol=TCP dir=in localport=22 action=allow
```

## Ansible Configuration Files

### ansible.cfg
```ini
[defaults]
host_key_checking = false
```

### inventory.txt
```
ansible01-jake

[webmin]
ansible02-jake

[windows]
mgmt01-jake
10.0.5.150

[windows:vars]
ansible_shell_type=powershell
```

## Playbooks

### webmin.yml
```yaml
---
- name: webmin SYS265
  hosts: webmin
  become: true
  vars:
    install_utilities: false
    firewalld_enable: true
  roles:
    - semuadmin.webmin
  tasks:
    - name: add firewall rule
      firewalld:
        port: 10000/tcp
        permanent: true
        state: enabled
```

### nginx.yml
```yaml
---
- name: install nginx SYS265
  hosts: ansible01-jake
  become: true
  roles:
    - geerlingguy.nginx
```

### windows_software.yml
```yaml
---
- name: install windows applications
  hosts: windows
  tasks:
    - name: Install Firefox, 7zip and Notepad++
      win_chocolatey:
        name:
          - firefox
          - 7zip
          - notepadplusplus
        state: present
```