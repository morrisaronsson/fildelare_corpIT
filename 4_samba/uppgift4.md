# Uppgift 4 - Samba

Windows pratar protokollet SMB, medan Linux använder NFS. Samba är en implementation av SMB

Uppgiften bygger på uppgift 3: samma tre VM:ar och samma NFS-share, men servern delar nu
mappen även via Samba. Jag kopierade mappen från uppgift 3 och ändrade först några saker.


## 1. Vagrantfile

Box, minne, CPU och private_network är oförändrade. Nya namn och IP:n gör att miljön kan köra samtidigt som uppgift 3. Följande ändringar gjorde jag:

Maskin namn: 
samba-server-iac, samba-client-iac, samba-client2-iac

Ip.adresser: 
.11, .52, .53

Nätverkskort:
virtio-raderna bortkommenterade

## 2. Inventory.ini

Jag ändrade ip adresserna så de kan köras samtidigt utan att krocka.

[nfs_server]
samba-server-iac ansible_host=192.168.56.11 ansible_ssh_private_key_file=~/.ssh/samba_server_key

[nfs_client]
samba-client-iac ansible_host=192.168.56.52 ansible_ssh_private_key_file=~/.ssh/samba_client_key
samba-client2-iac ansible_host=192.168.56.53 ansible_ssh_private_key_file=~/.ssh/samba_client2_key

## 3. nfs.yml

Jag använde AI för att konfigurera nfs filen. Den lade till följande kod:


- name: Configure Samba on server
  hosts: nfs_server
  become: true
  vars:
    samba_user: vagrant
  tasks:
    - name: Install Samba
      ansible.builtin.dnf:
        name: samba
        state: present

    - name: Install SELinux Python bindings
      ansible.builtin.dnf:
        name: python3-libsemanage
        state: present

    - name: Add share to smb.conf
      ansible.builtin.blockinfile:
        path: /etc/samba/smb.conf
        marker: "# {mark} ANSIBLE MANAGED SHARE"
        block: |
          [shared]
              path = {{ nfs_export_path }}
              valid users = @{{ nfs_group }}
              read only = no
              create mask = 0660
              directory mask = 2770
              force group = {{ nfs_group }}
      notify: Restart Samba

    - name: Allow Samba to read/write exported dir (SELinux)
      ansible.posix.seboolean:
        name: samba_export_all_rw
        state: true
        persistent: true

    - name: List existing Samba users
      ansible.builtin.command: pdbedit -L
      register: smb_users
      changed_when: false

    - name: Set Samba password for user
      ansible.builtin.shell: |
        printf '%s\n%s\n' '{{ samba_password }}' '{{ samba_password }}' | smbpasswd -s -a {{ samba_user }}
      when: samba_user not in smb_users.stdout
      no_log: true

    - name: Enable and start Samba
      ansible.builtin.service:
        name: "{{ item }}"
        state: started
        enabled: true
      loop:
        - smb
        - nmb

  handlers:
    - name: Restart Samba
      ansible.builtin.service:
        name: smb
        state: restarted

### Vad varje task gör

| Task | Syfte |

| `dnf` (samba) | Installerar Samba |
| `dnf` (python3-libsemanage) | Krävs av SELinux-modulen, annars misslyckas `seboolean` |
| `blockinfile` | Skriver `[shared]`-blocket i `/etc/samba/smb.conf`. Rör inte resten av filen |
| `ansible.posix.seboolean` | Slår på `samba_export_all_rw`, så att SELinux låter Samba skriva i exportmappen |
| `pdbedit` + `smbpasswd` | Skapar Samba-användaren `vagrant` om den saknas. Lösenordet anges vid körning och döljs med `no_log` |
| `service` | Startar och aktiverar `smb` och `nmb` |
| handler | Startar om `smb` bara när konfigurationen ändrats |

### Share-blocket i smb.conf

```ini
[shared]
    path = /srv/nfs/shared
    valid users = @nfsshare
    read only = no
    create mask = 0660
    directory mask = 2770
    force group = nfsshare
```

- `path`: mappen som delas, samma som NFS exporterar.
- `valid users = @nfsshare`: bara medlemmar i gruppen `nfsshare` får ansluta.
- `read only = no`: tillåter skrivning.
- `create mask = 0660` och `directory mask = 2770`: rättigheter för nya filer och mappar, samma som i NFS-uppsättningen.
- `force group = nfsshare`: alla filer får gruppen `nfsshare` oavsett protokoll, så Windows och Linux ser samma rättigheter.

### Varför Samba har egna lösenord och behöver SELinux

- Samba har en egen lösenordsdatabas, skild från Linux-lösenorden. Därför måste användaren läggas till med `smbpasswd`, även om Linux-användaren `vagrant` redan finns.
- SELinux är påslaget i Oracle Linux och blockerar som standard Samba från att skriva i mappar den inte "äger". Booleanen `samba_export_all_rw` tillåter det.
- Brandväggen (firewalld) var avstängd i boxen, så ingen regel behövdes. 

## 4. Körning

Nya maskiner ger nya SSH-nycklar, så jag kopierade dem till `~/.ssh/` i WSL:

```bash
cd /mnt/d/D_Documents/github/fildelare_corpIT/4_samba
cp .vagrant/machines/samba-server-iac/virtualbox/private_key ~/.ssh/samba_server_key
cp .vagrant/machines/samba-client-iac/virtualbox/private_key ~/.ssh/samba_client_key
cp .vagrant/machines/samba-client2-iac/virtualbox/private_key ~/.ssh/samba_client2_key
chmod 600 ~/.ssh/samba_*_key
ansible all -i inventory.ini -m ping
ansible-playbook -i inventory.ini nfs.yml -e samba_password='<lösenord>'
```

Samba-lösenordet anges med `-e` vid körning och står inte i någon fil i repot.

(Lägg in din utskrift av `PLAY RECAP` här.)

## 5. Test

Jag kopplade share:n i Windows (PowerShell):

```powershell
net use Z: \\192.168.56.11\shared /user:vagrant
Set-Content Z:\fran_windows.txt "hej fran windows"
dir Z:\
```

På en Linux-klient:

```bash
ls -l /mnt/nfs_shared
cat /mnt/nfs_shared/fran_windows.txt
echo "hej fran linux" > /mnt/nfs_shared/fran_linux.txt
```

- Filen skapad från Windows syntes på klienterna med gruppen `nfsshare`.
- Filen skapad på en klient dök upp i `Z:` efter en kort fördröjning. Det beror på att Windows cachar kataloglistor, och inte på att delningen är fel.
- Servern syntes även som en nätverksmapp i Utforskaren.