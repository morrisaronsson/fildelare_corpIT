##Fildelare för CorpIT: NFS, Vagrant, Ansible och Samba

Det här projektet visar hur man bygger en fildelningsmiljö steg för steg: först manuellt, sedan automatiserat, och till sist tillgänglig även för Windows.
Alla uppgifter använder samma upplägg: 1 server + 2 klienter som delar mappen `/srv/nfs/share(d)`.

Krav
VirtualBox
Vagrant (uppgift 2-4)
Ansible i WSL eller Linux (uppgift 3-4)
Oracle Linux 10 (hämtas automatiskt av Vagrant)
---

# Uppgift 1: NFS manuellt
Mål: Förstå vad som krävs för att dela en mapp mellan Linuxmaskiner.
Skapa maskiner. Klona en befintlig Oracle Linux-VM två gånger:
```bash
   VBoxManage clonevm Linux_Oracle_D --name nfs-server-dba26 --register
   VBoxManage clonevm Linux_Oracle_D --name Linux_Client --register
   ```
Kontrollera att varje maskin fått egen IP (`ip a`) och unikt hostname (`hostnamectl set-hostname`).
Servern. Installera NFS, skapa mappen och en gemensam grupp, och exportera:
```bash
   sudo dnf install -y nfs-utils
   sudo systemctl enable --now nfs-server
   sudo mkdir -p /srv/nfs/share
   sudo groupadd -g 2000 nfsusers
   sudo chgrp -R nfsusers /srv/nfs/share
   sudo chmod 2775 /srv/nfs/share
   ```
Lägg in i `/etc/exports`:
```
   /srv/nfs/share 192.168.1.0/24(rw,sync,no_subtree_check)
   ```
Aktivera och öppna brandväggen:
```bash
   sudo exportfs -ra
   sudo firewall-cmd --permanent --add-service=nfs
   sudo firewall-cmd --reload
   ```
Klienterna. Installera `nfs-utils`, skapa samma grupp med samma GID (2000) och montera:
```bash
   sudo mkdir -p /mnt/nfs/share
   sudo mount -t nfs 192.168.1.53:/srv/nfs/share /mnt/nfs/share
   ```
Gör monteringen permanent med en rad i `/etc/fstab`:
```
   192.168.1.53:/srv/nfs/share  /mnt/nfs/share  nfs  defaults,_netdev  0  0
   ```
Test. Skapa en fil från varje maskin och kontrollera med `ls -l` att alla syns överallt med gruppen `nfsusers`.

---
# Uppgift 2: Vagrant

Mål: Skapa hela miljön med ett kommando.
Alla tre maskiner definieras i en `Vagrantfile`. Viktiga inställningar:
`oraclelinux/10` som bas (box)
1 GB RAM och 1 CPU per maskin
Fasta IP-adresser i ett host-only-nätverk (`192.168.56.0/24`)
Delad mapp `/vagrant` avstängd, eftersom den inte behövs
```bash
vagrant up        # skapar och startar allt
vagrant status    # alla tre ska vara "running"
vagrant ssh nfs-server-iac
ping -c 2 192.168.56.13
```
Kommando	Gör
`vagrant halt`	Stänger ner alla maskiner
`vagrant up`	Startar dem igen
`vagrant destroy -f`	Raderar alla maskiner
---

![Alla maskiner igång](screenshots/1.png)

# Uppgift 3: Ansible
Mål: Automatisera allt som gjordes för hand i uppgift 1.
Filer:
`inventory.ini` listar maskinerna, grupperade som `[nfs_server]` och `[nfs_client]`, samt gemensamma variabler (IP, sökvägar, GID).
![Inventory.ini](screenshots/4.png)
`nfs.yml` är playbooken.
Servern: installerar `nfs-utils` och `acl`, skapar gruppen `nfsshare` (GID 2000), skapar exportmappen (läge `2770` + ACL), skriver exportraden, startar NFS och öppnar brandväggen om den är aktiv.
Klienterna: installerar `nfs-utils`, skapar samma grupp med samma GID, skapar monteringspunkten och monterar share:n (sparas i `/etc/fstab`).
Köra
Vagrant skapar nya SSH-nycklar varje gång maskinerna byggs. Kopiera dem till WSL och sätt rättigheter:
```bash
cp .vagrant/machines/nfs-server-iac/virtualbox/private_key ~/.ssh/server_key
cp .vagrant/machines/nfs-client-iac/virtualbox/private_key ~/.ssh/client_key
cp .vagrant/machines/nfs-client2-iac/virtualbox/private_key ~/.ssh/client2_key
chmod 600 ~/.ssh/server_key ~/.ssh/client_key ~/.ssh/client2_key
```
Testa anslutningen och kör playbooken:
```bash
ansible all -i inventory.ini -m ping
ansible-playbook -i inventory.ini nfs.yml
```
Test
Logga in på en klient (`vagrant ssh nfs-client-iac`). Logga ut och in igen först, så att gruppmedlemskapet gäller (kontrollera med `id`).
```bash
df -h | grep nfs
touch /mnt/nfs_shared/test_$(hostname)
ls -l /mnt/nfs_shared
```
Filer från båda klienterna syns på alla maskiner med gruppen `nfsshare` och rättigheterna `-rw-rw----+` (`+` betyder att en ACL gäller).
Idempotens
Kör playbooken en gång till. `PLAY RECAP` visar då `changed=0`: Ansible ändrar bara det som inte redan är rätt.
---
![PLAY RECAP](screenshots/5.png)

# Uppgift 4: Samba
Mål: Dela samma mapp till Windows via SMB, medan Linuxklienterna fortsätter använda NFS.
Bygger på uppgift 3 med nya namn (`samba-server-iac` m.fl.) och IP-adresser.
Playbooken har fått en extra del som:
Installerar Samba
Lägger ett `[shared]`-block i `/etc/samba/smb.conf`
Slår på SELinux-booleanen `samba_export_all_rw`
Skapar en Samba-användare
Startar `smb` och `nmb`
```ini
[shared]
    path = /srv/nfs/shared
    valid users = @nfsshare
    read only = no
    create mask = 0660
    directory mask = 2770
    force group = nfsshare
```
`force group` gör att alla filer får gruppen `nfsshare` oavsett om de skapas från Windows eller Linux.
Köra
Samba-lösenordet anges vid körning och sparas aldrig i någon fil:
```bash
ansible all -i inventory.ini -m ping
ansible-playbook -i inventory.ini nfs.yml -e samba_password='<lösenord>'
```
Test
I Windows (PowerShell):
```powershell
net use Z: \\192.168.56.11\shared /user:vagrant
Set-Content Z:\fran_windows.txt "hej fran windows"
dir Z:\
```
![Windows test](screenshots/6.png)

På en Linuxklient:
```bash
ls -l /mnt/nfs_shared
cat /mnt/nfs_shared/fran_windows.txt
echo "hej fran linux" > /mnt/nfs_shared/fran_linux.txt
```
Filen från Windows syns på Linuxklienterna med rätt grupp. Filen från Linux dyker upp i `Z:` efter en kort fördröjning, eftersom Windows cachar kataloglistor.

> - Samba har en egen lösenordsdatabas, så användaren måste läggas till med `smbpasswd` även om den finns i Linux.
> - SELinux blockerar som standard Samba från att skriva i mappen, därför behövs `samba_export_all_rw`.
> - Brandväggen var avstängd i boxen, så ingen regel behövdes.
---
Lärdomar
Gör det manuellt först. Då förstår man vad automatiseringen faktiskt gör.
Rättigheter handlar om siffror. Samma GID överallt, plus setgid-biten och ACL, gör att delade filer fungerar likadant för alla.
Automatisera. Vagrant + Ansible ger en miljö som kan byggas om med några få kommandon, och idempotensen gör det riskfritt att köra om.
Planera nätverket. Unika IP-adresser per uppgift gör att allt kan köra parallellt.
Tänk på säkerheten. Lösenord ska inte ligga i filer, och SELinux och brandvägg måste man ha koll på.