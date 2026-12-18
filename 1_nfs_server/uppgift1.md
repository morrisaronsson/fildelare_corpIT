# Uppgift 1 - NFS server och Linuxklienter

| Maskin | Roll | IP-adress |
| nfs-server-dba26 | NFS-server | 192.168.1.53 |
| oracle_dba26 | Klient 1 | 192.168.1.203 |
| Linux_Client | Klient 2 | 192.168.1.237 |

Servern delar mappen `/srv/nfs/share` till klienterna, som monterar den på `/mnt/nfs/share`.

## 1. Skapa de virtuella maskinerna

Jag utgick från min befintliga Oracle Linux-VM, `Linux_Oracle_D`, som blev klient 1.
Jag klonade den två gånger med VBoxManage, en gång för servern och en gång för klient 2:


VBoxManage clonevm Linux_Oracle_D --name nfs-server-dba26 --register
VBoxManage clonevm Linux_Oracle_D --name Linux_Client --register


Jag sänkte resurserna på de två nya maskinerna (RAM och CPU) så att de inte är för krävande,
eftersom labben inte behöver starka maskiner.

Eftersom klonerna är identiska kopior kontrollerade jag med `ip a` att varje maskin fick en
egen IP-adress. **[kontrollera]** Jag satte också unika hostnames:


sudo hostnamectl set-hostname nfs-server-dba26      # på servern
sudo hostnamectl set-hostname Linux_Client          # på klient 2


Jag stängde av det grafiska gränssnittet eftersom jag bara behöver ett textbaserat system.
Kommandot gör att maskinen startar i textläge, men programmen ligger kvar installerade:


sudo systemctl set-default multi-user.target


## 2. SSH-konfiguration

Jag loggade in på varje maskin, tog reda på IP-adressen och lade in dem i `~/.ssh/config`
(`vim ~/.ssh/config`), så att jag enkelt kan använda `ssh <namn>` för att ta mig in:


# Client 1
Host oracle_dba26
        Hostname 192.168.1.203
        User linton
        Port 22

# Server
Host nfs_server_dba26
        Hostname 192.168.1.53
        User linton
        Port 22

# Client 2
Host Linux_Client
        Hostname 192.168.1.237
        User linton
        Port 22


För att se vilken maskin jag sitter på ändrade jag prompten (`PS1`) i `~/.bashrc`
(`vim ~/.bashrc`), till exempel på klient 2:

bash
PS1='\[\e[1;32m\]\u@Linux_Client\[\e[1;0m\]:\[\e[1;34m\]\W\[\e[1;0m\]\$ '


## 3. Server

Installerade NFS-paketet och startade tjänsten (den startar även vid omstart):


sudo dnf install -y nfs-utils
sudo systemctl enable --now nfs-server


Skapade mappen som ska delas:


sudo mkdir -p /srv/nfs/share
sudo chown $USER:$USER /srv/nfs/share


Skapade en gemensam grupp med GID 2000 och lade till min användare i den. Gruppen ger
rättigheter till den delade mappen:


sudo groupadd -g 2000 nfsusers
sudo usermod -aG nfsusers linton
sudo chgrp -R nfsusers /srv/nfs/share
sudo chmod 2775 /srv/nfs/share


`2775` betyder: setgid-biten (2) gör att nya filer och mappar ärver gruppen `nfsusers`,
ägare och grupp får läsa, skriva och köra (7), och övriga får läsa och köra (5).

Exporterade mappen genom att redigera `/etc/exports` (`sudo vim /etc/exports`):


/srv/nfs/share 192.168.1.0/24(rw,sync,no_subtree_check)


Jag angav nätverksadressen `192.168.1.0/24` istället för varje klients IP. `/24` betyder
att alla adresser i 192.168.1.x får ansluta, så jag behöver inte lista varje klient.
Alternativen betyder: `rw` läs- och skrivåtkomst, `sync` skriver till disk innan servern
svarar, och `no_subtree_check` stänger av en kontroll som gör NFS långsammare.

Aktiverade exporten och kontrollerade den:


sudo exportfs -ra       # exportera om allt
sudo exportfs -v        # visa aktuella exports (verbose)


Öppnade brandväggen för NFS:


sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --reload
sudo firewall-cmd --info-service=nfs


## 4. Klienter (gjordes på båda)

Installerade NFS-verktygen och skapade en monteringspunkt:


sudo dnf install -y nfs-utils
sudo mkdir -p /mnt/nfs/share


Skapade samma grupp med **samma GID (2000)** som på servern och lade till min användare:


sudo groupadd -g 2000 nfsusers
sudo usermod -aG nfsusers linton


NFS jämför rättigheter med siffrorna (UID och GID), inte namnen. Därför måste GID 2000
vara densamma på alla maskiner. Min användare `linton` har samma UID på alla tre
eftersom maskinerna är kloner av samma VM.

Monterade share:n från servern:


sudo mount -t nfs 192.168.1.53:/srv/nfs/share /mnt/nfs/share


För att monteringen ska bli permanent la jag in en rad i `/etc/fstab`
(`sudo vim /etc/fstab`):


192.168.1.53:/srv/nfs/share  /mnt/nfs/share  nfs  defaults,_netdev  0  0


`_netdev` talar om att monteringen kräver nätverk, så den görs efter att nätverket är uppe.
Jag testade raden med `sudo mount -a`.

## 5. Test

Jag skapade en fil från varje maskin, och en fil med innehåll, och kontrollerade att allt
syntes på alla tre:


# Server
touch /srv/nfs/share/fran_server.txt
echo "hej fran servern" > /srv/nfs/share/hej.txt

# Klient 1 och klient 2
touch /mnt/nfs/share/fran_klient1.txt      # respektive fran_klient2.txt
cat /mnt/nfs/share/hej.txt

# På alla tre
ls -l /srv/nfs/share        # på servern
ls -l /mnt/nfs/share        # på klienterna


Filerna visade samma innehåll på alla maskiner och hade gruppen `nfsusers`, vilket visar att
setgid-biten och grupprättigheterna fungerar.
