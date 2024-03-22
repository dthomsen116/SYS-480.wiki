# Thomsen Tech Journal

# [Rocky-Conf.yaml](https://github.com/dthomsen116/SYS-480/blob/main/Scripts/modules/Scripts/Vyos/rocky-conf.yaml)

## Intro Variables and Hosts

```yaml
- name: Rocky Config
  hosts: rocky
  vars_prompt:
    - name: sudo_password
      prompt: "Enter sudo password for {{ ansible_user }}:"
      private: yes
  vars:
    ssh_dir: "/home/{{ ansible_user }}/.ssh"
    authorized_keys_file: "{{ ssh_dir }}/authorized_keys"
    sudoers_file: "/etc/sudoers.d/480"
    sudoers_dropin_entry: "480"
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

## Run NMCLI in order to network the new machine

```yaml

- name: run nmcli to change to static address
  nmcli:
    conn_name: "{{ device }}"
    ip4: "{{ lan_ip }}/{{ prefix }}"
    gw4: "{{ gateway }}"
    state: present
    type: ethernet
    dns4:  
      - "{{ dns }}"
      - "{{ gateway }}"
    method4: manual
  become: yes

```

## Bounce the box

```yaml
- name: bounce the box
  shell: 'sleep 5 && shutdown -r now'
  become: yes
  async: 1
  poll: 0
```

