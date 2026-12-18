# Uppgift 3 - Ansible

## 1. Vagrant

Jag utgick från Vagrantfile i uppgift 2 men gav maskinerna egna IP-adresser så att de inte
krockar med de andra uppgifterna: 

| Namn | Roll | IP-adress |
| nfs-server-iac | Server | 192.168.56.10 |
| nfs-client-iac | Klient 1 | 192.168.56.50 |
| nfs-client2-iac | Klient 2 | 192.168.56.51 |

## 2. inventory.ini

Jag skapade en inventory som talar om för Ansible vilka maskiner som finns, hur den når dem
och vilka variabler playbooken använder:

[nfs_server]
nfs-server-iac ansible_host=192.168.56.10 ansible_ssh_private_key_file=~/.ssh/server_key

[nfs_client]
nfs-client-iac ansible_host=192.168.56.50 ansible_ssh_private_key_file=~/.ssh/client_key
nfs-client2-iac ansible_host=192.168.56.51 ansible_ssh_private_key_file=~/.ssh/client2_key

[all:vars]
ansible_user=vagrant
ansible_ssh_common_args='-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null'
nfs_server_ip=192.168.56.10
nfs_client_subnet=192.168.56.0/24
nfs_export_path=/srv/nfs/shared
nfs_mount_path=/mnt/nfs_shared
nfs_gid=2000
nfs_group=nfsshare


- Grupperna `[nfs_server]` och `[nfs_client]` gör att playbooken kan rikta tasks mot rätt
  maskiner. Klient 2 behövde bara läggas till i `[nfs_client]`, så körs samma tasks
  automatiskt även på den.
- Variablerna i `[all:vars]` gäller för alla maskiner, så IP-adresser, sökvägar och GID
  står på ett ställe.

## 3. nfs.yml

Jag utgick från en mall för en server och en klient. Mallen exporterade mappen till en enda
klient-IP (`{{ nfs_client_ip }}`). Eftersom jag har två klienter ändrade jag exports-tasken
så att den släpper in hela subnätet via variabeln `nfs_client_subnet`:

```yaml
    - name: Configure /etc/exports
      ansible.builtin.lineinfile:
        path: /etc/exports
        regexp: "^{{ nfs_export_path }}\\s"
        line: "{{ nfs_export_path }} {{ nfs_client_subnet }}(rw,sync,no_subtree_check)"
        create: true
      notify: Re-export shares
```

`regexp` gör att raden ersätts istället för att dupliceras om den ändras.
Jag flyttade också grupp- och användartaskarna på klienterna före monteringen,
så att gruppen finns när share:n monteras.

Hela playbooken:

```yaml
---
- name: Configure NFS server
  hosts: nfs_server
  become: true
  tasks:
    - name: Install NFS utilities
      ansible.builtin.dnf:
        name:
          - nfs-utils
          - acl # access control list
        state: present # exist on target system

    - name: Create NFS shared group
      ansible.builtin.group:
        name: "{{ nfs_group }}"
        gid: "{{ nfs_gid }}"
        state: present

    - name: Add vagrant user to the shared group
      ansible.builtin.user:
        name: vagrant
        groups: "{{ nfs_group }}"
        append: true

    - name: Create export directory
      ansible.builtin.file:
        path: "{{ nfs_export_path }}"
        state: directory
        owner: root
        group: "{{ nfs_group }}"
        mode: "2770" # 2=setgid, 7=owner rwx, 7=group rwx, 0=others none
        # setgid -> file or subdir gets the dir group

    - name: Group rwx ACL on export directory
      ansible.posix.acl:
        path: "{{ nfs_export_path }}"
        entity: "{{ nfs_group }}"
        etype: group
        permissions: rwx
        state: present

    - name: Default ACL for files/dirs to inherit group rwx
      ansible.posix.acl:
        path: "{{ nfs_export_path }}"
        entity: "{{ nfs_group }}"
        etype: group
        permissions: rwx
        default: true
        state: present

    - name: Configure /etc/exports
      ansible.builtin.lineinfile: # ensure a line exists - idempotent
        path: /etc/exports
        regexp: "^{{ nfs_export_path }}\\s"
        line: "{{ nfs_export_path }} {{ nfs_client_subnet }}(rw,sync,no_subtree_check)"
        create: true
      notify: Re-export shares # trigger handler -> run exportfs -ra

    - name: Enable and start NFS server
      ansible.builtin.service:
        name: nfs-server
        state: started
        enabled: true

    - name: Check if firewalld is active
      ansible.builtin.command: systemctl is-active firewalld
      register: firewalld_state
      changed_when: false
      failed_when: false

    - name: Open NFS in firewalld
      ansible.posix.firewalld:
        service: nfs
        permanent: true
        immediate: true
        state: enabled
      when: firewalld_state.stdout == "active" # runs only when firewalld is active

  handlers:
    - name: Re-export shares
      ansible.builtin.command: exportfs -ra

- name: Configure NFS client
  hosts: nfs_client
  become: true
  tasks:
    - name: Install NFS utilities
      ansible.builtin.dnf:
        name: nfs-utils
        state: present

    - name: Create NFS shared group (same GID as server)
      ansible.builtin.group:
        name: "{{ nfs_group }}"
        gid: "{{ nfs_gid }}"
        state: present

    - name: Add vagrant user to the shared group
      ansible.builtin.user:
        name: vagrant
        groups: "{{ nfs_group }}"
        append: true

    - name: Create mount point
      ansible.builtin.file:
        path: "{{ nfs_mount_path }}"
        state: directory

    - name: Mount NFS share (and persist in fstab)
      ansible.posix.mount:
        src: "{{ nfs_server_ip }}:{{ nfs_export_path }}"
        path: "{{ nfs_mount_path }}"
        fstype: nfs
        opts: defaults,_netdev
        state: mounted
```

### Vad playbooken gör

**Servern**
- Installerar `nfs-utils` och `acl`.
- Skapar gruppen `nfsshare` (GID 2000) och lägger användaren `vagrant` i den.
- Skapar exportmappen med läge `2770`: setgid-biten (2) gör att nya filer ärver gruppen,
  och bara ägare och grupp har åtkomst.
- Sätter en ACL och en default-ACL, så att gruppen får läsa och skriva även nya filer.
- Skriver exportraden i `/etc/exports`, startar `nfs-server` och öppnar brandväggen
  om firewalld är aktiv.
- En handler kör `exportfs -ra` bara när exports ändrats.

**Klienterna**
- Installerar `nfs-utils`, skapar samma grupp med **samma GID** som på servern (NFS
  jämför rättigheter med siffror, inte namn), lägger `vagrant` i gruppen, skapar
  monteringspunkten och monterar share:n. Monteringen sparas även i `/etc/fstab`.

## 4. Köra

Kopiera Vagrants genererade SSH-nycklar till WSL och sätt rättigheter. SSH vägrar nycklar
med för öppna rättigheter. Nycklarna skapas först av `vagrant up`, och nya nycklar skapas
varje gång maskinerna byggs om.

```bash
cd /mnt/d/D_Documents/github/fildelare_corpIT/3_ansible
cp .vagrant/machines/nfs-server-iac/virtualbox/private_key ~/.ssh/server_key
cp .vagrant/machines/nfs-client-iac/virtualbox/private_key ~/.ssh/client_key
cp .vagrant/machines/nfs-client2-iac/virtualbox/private_key ~/.ssh/client2_key
chmod 600 ~/.ssh/server_key ~/.ssh/client_key ~/.ssh/client2_key
```

Jag testade anslutningen och körde sedan playbooken:

```bash
ansible all -i inventory.ini -m ping
ansible-playbook -i inventory.ini nfs.yml
```

Alla tre maskiner svarade med `pong`, och `PLAY RECAP` visade `failed=0`.
Share:n monteras av playbooken, så jag behöver inte köra `mount` för hand.

## 5. Test

Jag loggade in på klienterna (`vagrant ssh nfs-client-iac`, `vagrant ssh nfs-client2-iac`).
Eftersom `vagrant`-användaren lades i gruppen `nfsshare` av playbooken måste man logga ut
och in igen innan gruppen gäller. Kontrollera med `id`.

```bash
df -h | grep nfs                                    # visar 192.168.56.10:/srv/nfs/shared
touch /mnt/nfs_shared/test_$(hostname)              # en fil från varje klient
echo "hej fran klient 1" > /mnt/nfs_shared/hej.txt  # fil med innehåll, på klient 1
cat /mnt/nfs_shared/hej.txt                         # läses på klient 2
ls -l /mnt/nfs_shared
```

Filerna från båda klienterna syntes på båda maskinerna och på servern
(`ls -l /srv/nfs/shared`), med gruppen `nfsshare` och `-rw-rw----+`.
Gruppen kommer från setgid-biten, och `+` betyder att en ACL gäller.


## 6. Idempotens

Jag körde playbooken en andra gång. Då visade `PLAY RECAP` `changed=0` på alla maskiner, eftersom Ansible bara ändrar det som inte redan är rätt. 