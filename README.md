# Impostazioni di Arch su T560  

1. archinstall (+plasma-meta)

2. Azzerare tempo di boot

- `sudo nano /etc/default/grub`

- settare ```GRUB_TIMEOUT='0'``` e ```GRUB_TIMEOUT_STYLE=hidden``` a questo punto serve un update di *GRUB* con il comando `sudo grub-mkconfig -o /boot/grub/grub.cfg`   

3. Installazione software da *Discover*

- Floorp

4. Installazione software da shell

- `sudo pacman -Syu konsole`  
- `sudo pacman -Syu dolphin`
- `sudo pacman -Syu kate`  
- `sudo pacman -Syu telegram-desktop`  
- `sudo pacman -Syu mpv`  
- `sudo pacman -Syu ark`  
- `sudo pacman -Syu git`
- `sudo pacman -Syu fastfetch`
- `sudo pacman -Syu rsync`
- `sudo pacman -Syu tlp`
- `sudo pacman -Syu gwenview`
- `sudo pacman -S tree`  
- `sudo pacman -S transmission-gtk`  

5. **SSH**

- verificare se il pacchetto è installato

`sudo pacman -Q openssh`

- se non presente installare con:

`sudo pacman -Syu openssh`

- Avviare e abilitare il servizio:

`sudo systemctl enable --now sshd`

`ip a` per trovare l'ip della macchina

- apriamo su *ufw* l'accesso all'ip della macchi dalla quale vogliamo collegarci

`sudo ufw allow from 192.168.1.xxx to any port 22 proto tcp`

`sudo ufw reload` per ricaricare il firewall

`sudo ufw status verbose` per vedere la regola appena creata

6.  Installazione di *fish* e personalizzazione

- `sudo pacman -S fish`

- settare *fish* come shell predefinita -> creare in *konsole* un nuovo profilo, chiamarlo, ad esempio, *fish* e nel campo comando inserire la seguente stringa `/usr/bin/fish`  

- digitare `set -U fish_greeting ""` per eliminare la stringa di benvenuto

- Installare uno dei *[Nerd Font](https://github.com/ryanoasis/nerd-fonts?tab=readme-ov-file)*  
- Il mio preferito è *Meslo*:
```
git clone --depth 1 https://github.com/ryanoasis/nerd-fonts.git  
cd nerd-fonts  
./install.sh Meslo  
```
`fc-cache -fv`  

- andiamo nelle Preferenze del terminale e nella sezione del profilo settiamo il nerd font installato come predefinito e *10* come dimensione  

- Installare *[fisher](https://github.com/jorgebucaran/fisher)* + plugin *tide*  
seguiamo i passaggi per configurarlo, le mie scelte:  
**3 (Rainbow) - 1 (True color) - 2 (24-hour format) - 2 (Vertical) - 1 (Sharp) - 1 (Flat) - 4 (Two lines, character and frame) - 3 (Solid) - 2 (Yes) - 4 (Darkest) - 2 (Sparse) - 2 (Many icons) - 2 (Yes) - y (Per sovrascrivere i cambiamenti)**  

- Per terminare possiamo aggiungere qualche configurazione al file `/home/nomeutente/.config/fish/config.fish`  
es. *alias clera clear*  
    *alias vi="nvim"*  
    *alias nano="vi"*  

- Digitare `fish_config` per ulteriori configurazioni  

- Riavviare  

7. Avvio automatico del disco di rete  

- creiamo il punto di mount per i due dischi  

`sudo mkdir -p /mnt/NASm2`  
`sudo mkdir -p /mnt/seagate`    

- ora in 

`sudo nano /etc/fstab`

- aggiungere la seguente riga alla fine del file

```
//192.168.1.192/NASm2 /mnt/NASm2 cifs username=nomeutente,password=password,rw,uid=1000,gid=1000 0 0  
//192.168.1.192/seagate /mnt/seagate cifs username=username,password=password,rw,uid=1000,gid=1000,vers=3.0,_netdev,nofail,x-systemd.automount,x-systemd.idle-timeout=60 0 0
```  

- E una volta salvato il file, ricordati di lanciare questi due comandi

`sudo systemctl daemon-reload`
`sudo systemctl restart remote-fs.target`

7. Modifica la configurazione globale del DNS

##### 1. Apri il terminale su arch e apri il file di configurazione  
`sudo nano /etc/systemd/resolved.conf`

##### 2. Usa il codice con cautela.Cerca la sezione [Resolve], rimuovi il simbolo # se presente davanti alle righe e modificale inserendo esattamente questi valori:
```
[Resolve]
Domains=~local
MulticastDNS=no
LLMNR=no
```

Salva il file premendo CTRL+O, conferma con Invio ed esci con CTRL+X.

##### 3. Identifica la connessione attiva  
`nmcli connection show --active`

##### 4. Ipotizziamo che la tua rete si chiami "NomeDellaTuaWiFi". Sostituisci questo testo con il nome reale nei tre comandi successivi. Esegui questi tre comandi in sequenza nel terminale per forzare l'uso esclusivo del Pi-hole ed evitare che l'IPv6 del router crei interferenze. 

- Imposta il DNS sul tuo server ed esclude quelli automatici del router  
`sudo nmcli connection modify "NomeDellaTuaWiFi" ipv4.dns "192.168.1.192" ipv4.ignore-auto-dns yes`  

- Ignora l'IPv6 su questa connessione per evitare bypass del DNS  
`sudo nmcli connection modify "NomeDellaTuaWiFi" ipv6.method "ignore"`  

- Dice a NetworkManager di gestire l'estensione .local tramite questo DNS  
`sudo nmcli connection modify "NomeDellaTuaWiFi" ipv4.dns-search "~local"`  

##### 5. Applica le modifiche e svuota la cache  
`sudo nmcli connection down "NomeDellaTuaWiFi" && sudo nmcli connection up "NomeDellaTuaWiFi" && sudo systemctl restart systemd-resolved && sudo resolvectl flush-caches`  

##### 6. Controlla se arch ora vede correttamente la strada verso il server  
`resolvectl query portainer.local`  

  * Per evitare conflitti tra le *WebUi* o se ci sono problemi a far digerire pihole come DNSResolve, andiamo a modificare il file `/etc/hosts` nel seguente modo: 

`sudo nano /etc/hosts`  

aggiungiamo al file le seguenti linee  

```
192.168.1.xxx   pihole.local  
192.168.1.xxx   webmin.local  
192.168.1.xxx   portainer.local  
192.168.1.xxx   bentopdf.local  
ecc.  
```  

8. *script* per **mpv** da aggiungere nella cartella */home/.config/mpv/scripts*: **[autoload.lua](https://github.com/mpv-player/mpv/blob/master/TOOLS/lua/autoload.lua)** - **[blacklist-extensions.lua](https://github.com/occivink/mpv-scripts/blob/master/scripts/blacklist-extensions.lua)**  

- File da aggiungere nella cartella */home/.config/mpv/script-opts*:  

#### autoload.conf  
```
directory_mode=ignore
```

#### blacklist_extension.conf
```
# only one of blacklist, whitelist should be defined at a time

# only allow video and image formats
whitelist=mkv,webm,mp4,avi

# alternatively, blacklist formats commonly found near videos
#blacklist=srt,ass,mks,mka,png,jpg,jpeg,gif

remove_files_without_extension=yes

# if the script should be applied only at the beginning, or anytime the playlist changes
oneshot=yes
```

- Per poter scorrere tra i file di una cartella con i tasti *PG ↑ & PG ↓* creare il file *input.conf* nella cartella */home/.config/mpv* con le seguenti righe:

```
PGUP playlist-prev ; show-text "${playlist-pos-1}/${playlist-count}"
PGDWN playlist-next ; show-text "${playlist-pos-1}/${playlist-count}"
```  

9. Generare la chiave SSH

`ssh-keygen -t ed25519`

`ssh-copy-id 192.168.1.xxx`

`ssh 192.168.1.xxx`  per test  

- in caso di formattazione del dispositivo al quale si era inviata la key riceveremo un messaggio di errore relativo alla key qualora tentassimo di riconnetterci, dobbiamo quindi cancellare la vecchia key e rimandarla con i seguenti comandi

`ssh-keygen -R <IP_DEL_SERVER>`

`ssh-copy-id <utente>@<IP_DEL_SERVER>`

10. Installare stampante Canon TS3300 series

`sudo pacman -S cups avahi nss-mdns`

`sudo systemctl enable --now avahi-daemon.service`

- Installare il software *Acquisizione immagini* da Discover.

11. *neovim*

- `sudo pacman -Syu neovim`
- serve un *nerd-fonts*
- `sudo pacman -S git base-devel ripgrep unzip wget` se non già installati  
- `sudo pacman -Syu tree-sitter-cli`
- copiare il contenuto della cartella **nvim** di backup */home/username/.config/nvim/*
- riavviare nvim
