# Ansible Disconnected - OpenShift Airgap Setup

Questo progetto Ansible automatizza il processo di download, installazione e configurazione DNS per OpenShift in un ambiente air-gapped (disconnesso).

> 📖 **Guide rapide:**
> - [QUICK_START.md](QUICK_START.md) - Comandi essenziali
> - [WORKFLOW.md](WORKFLOW.md) - Diagramma del flusso di lavoro completo
> - [EXAMPLE_RUN.md](EXAMPLE_RUN.md) - Esempio pratico di esecuzione completa
> - [DNS_MANAGEMENT.md](DNS_MANAGEMENT.md) - Gestione DNS con systemd-resolved, NetworkManager, dnsmasq

## Descrizione

Il playbook è organizzato in tre fasi principali:

1. **Download**: Scarica tutti i pacchetti e le dipendenze necessarie su una macchina con connessione internet
2. **Install**: Installa i pacchetti scaricati su una macchina disconnessa (air-gapped)
3. **DNS (BIND)**: Configura BIND come server DNS per il cluster OpenShift

## Prerequisiti

- Ansible installato sulla macchina di controllo
- Accesso SSH alle macchine target (se non si usa localhost)
- Python 3.x installato sulle macchine target
- RHEL/CentOS/Rocky Linux 8/9 sulle macchine target

## Struttura del progetto

```
ansible_disconnected/
├── playbooks/
│   └── openshift_airgap.yml        # Playbook principale
├── roles/
│   ├── download/                   # Role per il download dei pacchetti
│   ├── install/                    # Role per l'installazione
│   └── bind/                       # Role per la configurazione DNS
│       ├── defaults/
│       │   └── main.yml           # Variabili di default DNS
│       ├── tasks/
│       │   └── main.yaml          # Task di configurazione BIND
│       ├── templates/
│       │   ├── named.conf.j2      # Template configurazione BIND
│       │   ├── forward-zone.j2    # Template zona forward DNS
│       │   ├── reverse-zone.j2    # Template zona reverse DNS
│       │   └── resolv.conf.j2     # Template resolv.conf
│       └── handlers/
│           └── main.yml           # Handler per restart BIND
├── group_vars/
│   ├── bastion_online.yml         # Variabili per la fase download
│   ├── bastion_offline.yml        # Variabili per la fase install
│   └── dns_config.yml             # Variabili per la configurazione DNS
├── host_vars/
│   └── localhost.yml              # Variabili specifiche per localhost
├── inventory.yml                   # File di inventario (host remoti)
└── inventory_local.yml             # File di inventario per localhost
```

## Come funziona il caricamento delle variabili

Ansible carica le variabili in questo ordine (le ultime sovrascrivono le precedenti):

1. **defaults/main.yml** nei role → Valori di default
2. **group_vars/** → Variabili per gruppi di host
3. **host_vars/** → Variabili per host specifici
4. **vars_files** nel playbook → Include esplicito di file di variabili
5. **vars** nel playbook → Variabili definite direttamente nel playbook

**Perché inventory_local.yml è importante:**
- Quando usi `-i inventory_local.yml`, localhost viene associato al gruppo `bastion_offline`
- Ansible carica automaticamente `group_vars/bastion_offline.yml` e `group_vars/dns_config.yml`
- Il playbook include anche `vars_files` come backup

**Cosa succede con `-i localhost,`:**
- Localhost NON è associato a nessun gruppo
- Le `group_vars` NON vengono caricate automaticamente
- Le variabili vengono caricate solo tramite `vars_files` nel playbook

## Configurazione

### 1. Inventory

Modifica il file `inventory.yml` per definire i tuoi host:

```yaml
bastion_online:
  hosts:
    online-host:
      ansible_host: 192.168.1.100

bastion_offline:
  hosts:
    offline-host:
      ansible_host: 192.168.69.6
```

### 2. Variabili DNS

Modifica `group_vars/dns_config.yml` per personalizzare la configurazione DNS del tuo cluster:

```yaml
cluster_name: "ocp"              # Nome del cluster
base_domain: "disco.local"       # Dominio base
dns_server_ip: "192.168.69.6"    # IP del DNS server

# Definisci gli IP dei nodi del cluster
bootstrap_node:
  name: "bootstrap"
  ip: "192.168.69.10"

master_nodes:
  - { name: "master-0", ip: "192.168.69.11" }
  - { name: "master-1", ip: "192.168.69.12" }
  - { name: "master-2", ip: "192.168.69.13" }

worker_nodes:
  - { name: "worker-0", ip: "192.168.69.21" }
  - { name: "worker-1", ip: "192.168.69.22" }
```

### 3. Variabili OpenShift

Modifica `group_vars/bastion_online.yml` e `group_vars/bastion_offline.yml` per configurare versione OpenShift, path, registry, ecc.

**Configurazione CoreOS (bastion_online.yml):**
```yaml
# CoreOS (RHCOS) download
download_coreos: true              # Abilita/disabilita download CoreOS
coreos_version: "latest"           # Versione CoreOS (di solito "latest")

# Quali artifacts CoreOS scaricare
coreos_artifacts:
  - iso              # ISO live per boot dei nodi (ESSENZIALE per bare metal)
  - rootfs           # Root filesystem (ESSENZIALE)
  - kernel           # Kernel per PXE boot (opzionale)
  - initramfs        # InitramFS per PXE boot (opzionale)
  - metal            # Immagine metal raw (opzionale)
```

**Nota**: Per installazioni bare metal standard, bastano `iso` e `rootfs`. Gli altri artifacts sono utili per PXE boot o installazioni avanzate.

## Come usare

### Test configurazione variabili (opzionale ma consigliato)

Prima di eseguire le fasi principali, verifica che le variabili vengano caricate correttamente:

```bash
ansible-playbook playbooks/test_vars.yml -i inventory_local.yml
```

Questo comando:
- Verifica che tutte le variabili necessarie siano definite
- Mostra i valori delle variabili caricate
- Ti aiuta a identificare problemi di configurazione prima di eseguire le fasi principali

### Fase 1: Download dei pacchetti (su macchina online)

Esegui il playbook con il tag `download` per scaricare tutti i pacchetti necessari:

```bash
ansible-playbook playbooks/openshift_airgap.yml -i inventory.yml --tags download
```

Questo comando:
- Scarica tutti i pacchetti e le dipendenze necessarie (OpenShift CLI tools, oc-mirror, mirror-registry)
- Scarica le immagini container di OpenShift e gli operatori con `oc-mirror`
- Crea un archivio tar.gz completo in `/opt/ocp_airgap/ocp-airgap-<version>.tar.gz`
- Genera un checksum SHA256 per verificare l'integrità

**Struttura creata:**
```
/opt/ocp_airgap/
├── mirror_files/              # Immagini container mirrorate
├── clis/                      # OpenShift CLI tools + mirror-registry.tar.gz
├── coreos/                    # 💿 Immagini CoreOS/RHCOS (ISO, rootfs, kernel, initramfs)
├── pull_secret.json           # Red Hat pull secret
├── imageset-config.yaml       # Configurazione oc-mirror
├── TRANSFER_README.txt        # Istruzioni per il trasferimento
├── ocp-airgap-4.18.24.tar.gz  # 📦 ARCHIVIO FINALE - Copia questo su USB!
└── ocp-airgap-4.18.24.tar.gz.sha256  # Checksum per verifica
```

**Nota**: Il mirror registry rimane in formato tar.gz dentro `clis/` e verrà estratto sul bastion offline quando necessario.

**Dopo il download:**
Copia l'archivio su chiavetta USB/disco esterno:
```bash
cp /opt/ocp_airgap/ocp-airgap-4.18.24.tar.gz /mnt/usb/
cp /opt/ocp_airgap/ocp-airgap-4.18.24.tar.gz.sha256 /mnt/usb/
```

### Fase 2: Installazione (su macchina offline)

Una volta trasferito l'archivio sulla macchina disconnessa:

**1. Trasferisci l'archivio dalla chiavetta USB:**
```bash
# Monta la chiavetta (se non già montato)
mkdir -p /mnt/usb
mount /dev/sdb1 /mnt/usb

# Copia l'archivio
cp /mnt/usb/ocp-airgap-4.18.24.tar.gz /tmp/
cp /mnt/usb/ocp-airgap-4.18.24.tar.gz.sha256 /tmp/

# Verifica l'integrità
cd /tmp
sha256sum -c ocp-airgap-4.18.24.tar.gz.sha256
```

**2. Estrai l'archivio:**
```bash
# Crea la directory di destinazione
mkdir -p /opt/ocp_airgap

# Estrai l'archivio
tar -xzf /tmp/ocp-airgap-4.18.24.tar.gz -C /opt/ocp_airgap/
```

**3. Esegui l'installazione:**

**IMPORTANTE**: Usa l'inventory locale `inventory_local.yml` per caricare correttamente le variabili:

```bash
ansible-playbook playbooks/openshift_airgap.yml -i inventory_local.yml --tags install
```

Questo comando:
- Esegue l'installazione in locale sulla macchina disconnessa
- Installa il registry locale (Quay/Mirror Registry)
- Carica le immagini OpenShift dal file system nel registry locale
- Configura l'ambiente OpenShift
- Carica automaticamente le variabili da `group_vars/bastion_offline.yml`

### Fase 3: Configurazione DNS (BIND)

Per configurare il DNS server per OpenShift:

```bash
ansible-playbook playbooks/openshift_airgap.yml -i inventory_local.yml --tags bind
```

O usando il tag alternativo:

```bash
ansible-playbook playbooks/openshift_airgap.yml -i inventory_local.yml --tags dns
```

Questo comando:
- Installa e configura BIND
- Crea le zone DNS forward e reverse per il cluster
- Configura i record necessari per OpenShift:
  - **API**: api.ocp.disco.local, api-int.ocp.disco.local
  - **Apps**: *.apps.ocp.disco.local (wildcard per le applicazioni)
  - **etcd**: Record SRV per i nodi etcd
  - **Nodi**: Record A per bootstrap, master, worker
- Configura il firewall per permettere il traffico DNS
- Valida la configurazione DNS

### Esecuzione completa

Per eseguire tutte le fasi in sequenza (su macchina offline):

```bash
ansible-playbook playbooks/openshift_airgap.yml -i inventory_local.yml --tags install,bind
```

### Differenza tra inventory_local.yml e localhost

**inventory_local.yml** (CONSIGLIATO):
- Usa questo file quando esegui sulla macchina locale
- Mappa `localhost` al gruppo `bastion_offline`
- Carica automaticamente `group_vars/bastion_offline.yml` e `group_vars/dns_config.yml`
- Comando: `ansible-playbook playbooks/openshift_airgap.yml -i inventory_local.yml --tags install,bind`

**-i localhost,** (NON CONSIGLIATO per questo progetto):
- Tratta localhost come host senza gruppo
- NON carica automaticamente le group_vars
- Le variabili vengono comunque caricate tramite `vars_files` nel playbook (come fallback)
- Comando: `ansible-playbook playbooks/openshift_airgap.yml -i localhost, --connection=local --tags install,bind`

### Esecuzione con inventory remoto

Se stai eseguendo da una macchina di controllo verso un host remoto:

```bash
# Download su host online
ansible-playbook playbooks/openshift_airgap.yml -i inventory.yml --tags download

# Install + DNS su host offline
ansible-playbook playbooks/openshift_airgap.yml -i inventory.yml --tags install,bind
```

## Configurazione DNS Dettagliata

> 📘 **Per una guida completa sulla gestione DNS con systemd-resolved, NetworkManager e dnsmasq:**
> Vedi [DNS_MANAGEMENT.md](DNS_MANAGEMENT.md)

Il role BIND **rileva automaticamente** quale sistema di gestione DNS è presente (systemd-resolved, NetworkManager, dnsmasq) e configura di conseguenza. Non devi preoccuparti dei dettagli - funziona out-of-the-box su:
- ✅ Ubuntu/Debian (systemd-resolved)
- ✅ RHEL/CentOS/Rocky Linux (NetworkManager)
- ✅ Fedora (systemd-resolved + NetworkManager)
- ✅ Sistemi legacy (gestione diretta resolv.conf)

### Record DNS creati

Il role BIND crea automaticamente i seguenti record DNS essenziali per OpenShift:

#### Record A
- `bastion.ocp.disco.local` → IP del bastion
- `bootstrap.ocp.disco.local` → IP del bootstrap
- `master-0.ocp.disco.local` → IP del master 0
- `master-1.ocp.disco.local` → IP del master 1
- `master-2.ocp.disco.local` → IP del master 2
- `worker-0.ocp.disco.local` → IP del worker 0
- `worker-1.ocp.disco.local` → IP del worker 1
- `etcd-0.ocp.disco.local` → IP del master 0 (per etcd)
- `etcd-1.ocp.disco.local` → IP del master 1 (per etcd)
- `etcd-2.ocp.disco.local` → IP del master 2 (per etcd)
- `api.ocp.disco.local` → IP del load balancer
- `api-int.ocp.disco.local` → IP del load balancer
- `*.apps.ocp.disco.local` → IP del load balancer (wildcard)

#### Record SRV
- `_etcd-server-ssl._tcp.ocp.disco.local` → Record SRV per i nodi etcd

#### Record PTR (Reverse DNS)
- Record PTR per tutti gli IP configurati

### Test DNS

Dopo la configurazione, puoi testare il DNS con:

```bash
# Test risoluzione API
dig @localhost api.ocp.disco.local

# Test risoluzione wildcard apps
dig @localhost test.apps.ocp.disco.local

# Test reverse lookup
dig @localhost -x 192.168.69.11

# Test record SRV etcd
dig @localhost _etcd-server-ssl._tcp.ocp.disco.local SRV
```

### Verifica manuale configurazione BIND

```bash
# Verifica sintassi configurazione
named-checkconf

# Verifica zona forward
named-checkzone ocp.disco.local /var/named/ocp.disco.local.zone

# Verifica zona reverse
named-checkzone 69.168.192.in-addr.arpa /var/named/69.168.192.in-addr.arpa.zone

# Stato del servizio
systemctl status named
```

## Personalizzazione

### Aggiungere più worker nodes

Modifica `group_vars/dns_config.yml`:

```yaml
worker_nodes:
  - { name: "worker-0", ip: "192.168.69.21" }
  - { name: "worker-1", ip: "192.168.69.22" }
  - { name: "worker-2", ip: "192.168.69.23" }
  - { name: "worker-3", ip: "192.168.69.24" }
```

### Usare un Load Balancer dedicato

Se hai un Load Balancer separato, modifica `group_vars/dns_config.yml`:

```yaml
lb_node:
  name: "haproxy"
  ip: "192.168.69.5"
```

### Cambiare DNS forwarders

Per usare DNS forwarders diversi:

```yaml
dns_forwarders:
  - "1.1.1.1"
  - "1.0.0.1"
```

## Troubleshooting

### DNS non risolve

```bash
# Controlla che named sia attivo
systemctl status named

# Controlla i log
journalctl -u named -f

# Verifica che il firewall permetta DNS
firewall-cmd --list-services | grep dns
```

### Modificare una zona DNS

Dopo aver modificato i template o le variabili:

```bash
# Ri-esegui solo il role bind
ansible-playbook playbooks/openshift_airgap.yml -i localhost, --connection=local --tags bind

# Verifica le modifiche
rndc reload
```

### Reset completo DNS

```bash
# Stop del servizio
systemctl stop named

# Backup della configurazione esistente
cp -r /var/named /var/named.backup
cp /etc/named.conf /etc/named.conf.backup

# Ri-esegui il role
ansible-playbook playbooks/openshift_airgap.yml -i localhost, --connection=local --tags bind
```

## Note Importanti

- **Trasferimento file**: Un singolo archivio tar.gz contiene tutto il necessario. Copia solo quello dalla macchina online a quella offline tramite USB/disco esterno
- **Verifica integrità**: Usa sempre il checksum SHA256 per verificare che l'archivio non sia corrotto durante il trasferimento
- **Spazio disco**: Assicurati di avere abbastanza spazio:
  - Macchina online: ~100-150 GB in `/opt/ocp_airgap` (per download + archivio)
  - Macchina offline: ~100 GB in `/opt/ocp_airgap` (per l'archivio estratto)
  - Registry offline: ~50-70 GB in `/opt/quay-root` (per il registry locale)
- **Configurazione DNS**: Il DNS deve essere configurato PRIMA dell'installazione di OpenShift
- **Persistenza DNS**: La configurazione di `/etc/resolv.conf` può essere sovrascritta da NetworkManager. Per renderla permanente, considera di usare NetworkManager o disabilitare il suo controllo su resolv.conf
- **Firewall**: Assicurati che il firewall permetta il traffico DNS (porta 53 TCP/UDP)
- **SELinux**: I file di zona devono avere il contesto SELinux corretto (`named_zone_t`)

## Uso delle immagini CoreOS/RHCOS

Dopo l'estrazione dell'archivio sul bastion offline, troverai le immagini CoreOS in `/opt/ocp_airgap/coreos/`:

### Per installazione bare metal con ISO

1. **Copia l'ISO su chiavetta/disco USB bootabile:**
```bash
# Identifica il device USB
lsblk

# Scrivi l'ISO su USB (ATTENZIONE: sostituisci /dev/sdX con il tuo device!)
sudo dd if=/opt/ocp_airgap/coreos/rhcos-4.18-live.x86_64.iso of=/dev/sdX bs=4M status=progress
sync
```

2. **Usa l'ISO per il boot dei nodi:**
   - Bootstrap node
   - Master nodes
   - Worker nodes

3. **Durante il boot, l'installazione utilizzerà automaticamente il rootfs** dalla directory coreos/

### Per installazione con PXE boot

Se usi PXE boot, copia i file necessari sul tuo server TFTP/HTTP:

```bash
# Crea directory HTTP per CoreOS
sudo mkdir -p /var/www/html/rhcos

# Copia i file necessari
sudo cp /opt/ocp_airgap/coreos/rhcos-4.18-live-kernel-x86_64 /var/www/html/rhcos/
sudo cp /opt/ocp_airgap/coreos/rhcos-4.18-live-initramfs.x86_64.img /var/www/html/rhcos/
sudo cp /opt/ocp_airgap/coreos/rhcos-4.18-live-rootfs.x86_64.img /var/www/html/rhcos/

# Configura il tuo server PXE per usare questi file
```

### Verifica versione CoreOS

```bash
# Controlla quale versione è stata scaricata
ls -lh /opt/ocp_airgap/coreos/
```

## Requisiti di rete per OpenShift

Oltre al DNS, assicurati che la rete permetta:
- Porto 6443 (Kubernetes API)
- Porto 22623 (Machine Config Server)
- Porto 443/80 (Ingress/Router)
- Porto 2379-2380 (etcd)

## Riferimenti

- [OpenShift Documentation - Installing on bare metal](https://docs.openshift.com/container-platform/latest/installing/installing_bare_metal/installing-bare-metal.html)
- [OpenShift DNS Requirements](https://docs.openshift.com/container-platform/latest/installing/installing_bare_metal/installing-bare-metal-network-customizations.html#installation-dns-user-infra_installing-bare-metal-network-customizations)
- [BIND Documentation](https://bind9.readthedocs.io/)

## Licenza

Questo progetto è fornito "as is" per scopi educativi e di automazione.
