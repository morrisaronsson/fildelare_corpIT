# Uppgift 2 - Vagrant

Jag använde Vagrant med VirtualBox som provider. Alla tre maskinerna definieras i en enda
`Vagrantfile`, så att hela miljön kan skapas med ett kommando (`vagrant up`).

| Namn | Roll | IP-adress |
| nfs-server-iac | Server | 192.168.56.13 |
| nfs-client-iac | Klient 1 | 192.168.56.55 |
| nfs-client2-iac | Klient 2 | 192.168.56.56 |

Jag valde unika IP-adresser så att de inte krockar med de andra uppgifterna, som kan köra
samtidigt.

## Vagrantfile


Vagrant.configure("2") do |config|
    config.vm.box = "oraclelinux/10"
    config.vm.box_url = "https://oracle.github.io/vagrant-projects/boxes/oraclelinux/10.json"

    config.vm.provider "virtualbox" do |vb|
        vb.memory = 1024
        vb.cpus = 1
    end

# Denna skapar servern

    config.vm.synced_folder ".", "/vagrant", disabled:  true

    config.vm.define "nfs-server-iac" do |s|
        s.vm.hostname = "nfs-server-iac"
        s.vm.network "private_network", ip: "192.168.56.13"
        s.vm.provider "virtualbox" do |vb|
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end

# Denna skapar klient 1

    config.vm.define "nfs-client-iac" do |s|
        s.vm.hostname = "nfs-client-iac"
        s.vm.network "private_network", ip: "192.168.56.55"
        s.vm.provider "virtualbox" do |vb|
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end

# Denna skapar klient 2

    config.vm.define "nfs-client2-iac" do |s|
        s.vm.hostname = "nfs-client2-iac"
        s.vm.network "private_network", ip: "192.168.56.56"
        s.vm.provider "virtualbox" do |vb|
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end

end
```

# Förklaring av viktiga rader

- `config.vm.box = "oraclelinux/10"`: alla maskiner använder Oracle Linux 10 som bas.
  `box_url` pekar på Oracles egen boxlista, varifrån Vagrant hämtar den.
- `vb.memory = 1024` och `vb.cpus = 1`: varje VM får 1 GB RAM och 1 CPU-kärna, eftersom
  maskinerna inte behöver vara kraftfulla. Inställningen gäller alla tre.
- `synced_folder ... disabled: true`: stänger av delningen av projektmappen till `/vagrant`,
  eftersom den inte behövs.
- `config.vm.define "..."`: skapar en namngiven maskin. Namnet används i kommandon som
  `vagrant ssh nfs-server-iac`.
- `s.vm.hostname`: sätter maskinens hostname.
- `private_network` med `ip`: ger varje maskin en fast adress i ett host-only-nätverk
  (`192.168.56.0/24`), så att maskinerna kan nå varandra och hostmaskinen.
- `--nictype2 virtio`: byter typ på det andra nätverkskortet (host-only-nätverket) till virtio.

## Köra

vagrant up
vagrant status


Alla tre maskiner ska stå som `running`:


nfs-server-iac            running (virtualbox)
nfs-client-iac            running (virtualbox)
nfs-client2-iac           running (virtualbox)


Jag loggade in på servern med: 

vagrant ssh nfs-server-iac


Sedan körde jag ping test för att se så att de tog emot data.

ping -c 2 192.168.56.13

Följande kommando används för att hantera maskinerna

| `vagrant halt` | Stänger ner alla maskiner |
| `vagrant up` | Startar dem igen |
| `vagrant destroy -f` | Raderar alla maskiner |

## Resultat

Tre virtuella maskiner (1 server, 2 klienter) skapas med ett enda `vagrant up`, och de kan
nå varandra via sina fasta IP-adresser.