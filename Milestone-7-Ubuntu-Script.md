# Thomsen Tech Journal

# [Ubu-Conf.yaml](https://github.com/dthomsen116/SYS-480/blob/main/Scripts/modules/Scripts/Vyos/Ubu-conf.yaml)

## Intro Variables and Hosts

```yaml
---
- name: Ubuntu Config
  hosts: ubuntu
  vars_prompt:
    - name: sudo_password
      prompt: "Enter sudo password for {{ ansible_user }}:"
      private: yes
  vars:
    ssh_dir: "/home/{{ ansible_user }}/.ssh"
    authorized_keys_file: "{{ ssh_dir }}/authorized_keys"
    sudoers_file: "/etc/sudoers.d/480"
    ansible_user: deployer
    ansible_become_pass: "{{ sudo_password }}"

```

The first part of this script sets variables for paths and users that will be called upon later

## Creating the SSH Directory and uploading the pub_key (used for hardening and SSH keys)

```yaml

- name: Create SSH directory
  file:
    path: "{{ ssh_dir }}"
    state: directory
    mode: '0700'

```

```yaml

- name: Create authorized_keys file
  file:
    path: "{{ authorized_keys_file }}"
    state: touch
    mode: '0600'


```

```yaml

- name: Copy public key to authorized_keys file
  blockinfile:
    dest: "{{ authorized_keys_file }}"
    block: "{{ pub_key }}"


```

## Create the Sudoers file and move the user into it. 

```yaml

- name: Create sudoers file for 480
  file:
    path: "{{ sudoers_file }}"
    state: touch
    mode: '0440'
  become: yes

```

```yaml

- name: Create drop in entry in /etc/sudoers.d/480
  lineinfile:
    path: "{{ sudoers_file }}"
    line: "{{ ansible_user }} ALL=(ALL) NOPASSWD:ALL"
    create: yes
    state: present
  become: yes

```

## Change the Hostname and add hosts to the host file

```yaml

- name: Change hostname
  hostname:
    name: "{{ hostname }}"
  become: yes
```

```yaml
- name: add hosts to host file
  lineinfile:
    path: /etc/hosts
    line: "127.0.1.1 {{ hostname }}"
  become: yes
```

## Instead of NMCLI, Using a template for Netplan then bounce the box. First must delete the old one and copy in the new one.  

```yaml

    - name: Delete original Netplan config file
      file:
        path: /etc/netplan/00-installer-config.yaml
        state: absent
      become: yes

#Help from CDB (github.com/cdbizzle) to correct this task and pathing issues I was having
    - name: Copy Netplan config file
      become: yes
      template:
        src: /home/david/Documents/SYS-480/Scripts/modules/Scripts/Vyos/Inventory/00-installer-config.yaml.j2
        dest: /etc/netplan/00-installer-config.yaml
        mode: "0775"
        owner: root
        group: root
      

    - name: Apply netplan configuration and reboot
      become: yes
      shell: |
        sudo netplan apply
        sudo reboot
      async: 45
      poll: 0
```

