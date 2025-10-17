# Esempio Pratico di Esecuzione

Esempio completo di esecuzione del progetto dall'inizio alla fine.

## Scenario

- **Macchina Online**: 192.168.1.100 (con internet)
- **Macchina Offline**: 192.168.69.6 (bastion air-gapped)
- **Cluster Name**: ocp
- **Base Domain**: disco.local
- **OCP Version**: 4.17.16

## Step 0: Preparazione Iniziale

### Sulla macchina di controllo (dove è installato Ansible)

```bash
# Clone o copia il progetto
cd /root/workdir/ansible_disconnected

# Verifica che Ansible sia installato
ansible --version

# Output atteso:
# ansible [core 2.x.x]
```

## Step 1: Configurazione File

### 1.1 Modifica inventory.yml

```bash
cat > inventory.yml << 'EOF'
---
all:
  children:
    bastion_online:
      hosts:
        online-host:
          ansible_host: 192.168.1.100
          ansible_user: root
          
    bastion_offline:
      hosts:
        offline-host:
          ansible_host: 192.168.69.6
          ansible_user: root
EOF
```

### 1.2 Verifica group_vars/bastion_online.yml

```bash
cat group_vars/bastion_online.yml

# Deve contenere almeno:
# workdir: /opt/ocp_airgap
# ocp_version: "4.17.16"
# architecture: "x86_64"
```

### 1.3 Personalizza group_vars/dns_config.yml

```bash
# Modifica con gli IP reali dei tuoi nodi
vim group_vars/dns_config.yml

# Esempio configurazione:
cluster_name: "ocp"
base_domain: "disco.local"
dns_server_ip: "192.168.69.6"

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

## Step 2: Fase Download (Macchina Online)

```bash
# Esegui il download sulla macchina online
ansible-playbook playbooks/openshift_airgap.yml -i inventory.yml --tags download

# Output atteso:
# PLAY [PHASE 1 - Download airgap content] *******************************
# 
# TASK [download : Download OCP client] ***********************************
# changed: [online-host]
# 
# TASK [download : Download OpenShift installer] **************************
# changed: [online-host]
# 
# TASK [download : Mirror OpenShift images] *******************************
# changed: [online-host]
# 
# PLAY RECAP **************************************************************
# online-host : ok=X changed=Y unreachable=0 failed=0
```

### Verifica file scaricati (sulla macchina online)

```bash
# SSH sulla macchina online
ssh root@192.168.1.100

# Verifica i file
ls -lh /opt/ocp_airgap/
# Dovresti vedere:
# - mirror_files/
# - oc binary
# - openshift-install binary
# - pull_secret.json

# Verifica dimensione
du -sh /opt/ocp_airgap/
# Output: ~50-100GB (dipende dalla versione OCP)
```

## Step 3: Trasferimento File

### Metodo 1: Disco Esterno

```bash
# Sulla macchina online
# Monta disco esterno
mount /dev/sdb1 /mnt/usb

# Copia i file
rsync -avP /opt/ocp_airgap/ /mnt/usb/ocp_airgap/

# Verifica copia
du -sh /mnt/usb/ocp_airgap/

# Smonta
umount /mnt/usb

# --- Trasferimento fisico del disco ---

# Sulla macchina offline
# Monta disco
mount /dev/sdb1 /mnt/airgap_disk

# Verifica
ls -lh /mnt/airgap_disk/ocp_airgap/
```

### Metodo 2: SCP (se c'è connettività temporanea)

```bash
# Dalla macchina online alla offline
scp -r /opt/ocp_airgap/ root@192.168.69.6:/mnt/airgap_disk/
```

## Step 4: Fase Install (Macchina Offline)

### 4.1 Test configurazione variabili

```bash
# Sulla macchina di controllo o direttamente sulla offline
ansible-playbook playbooks/test_vars.yml -i inventory_local.yml

# Output atteso:
# TASK [Display tutte le variabili caricate] ******************************
# ok: [localhost] => {
#     "msg": [
#         "=== VARIABILI OPENSHIFT ===",
#         "OCP Version: 4.17.16",
#         "Mirror Root: /opt/ocp_mirror",
#         ...
#         "=== VARIABILI DNS ===",
#         "Cluster Name: ocp",
#         "Base Domain: disco.local",
#         ...
#     ]
# }
#
# TASK [Verifica variabili critiche] *************************************
# ok: [localhost] => {
#     "msg": "OK: Tutte le variabili critiche sono definite correttamente."
# }
```

### 4.2 Esegui installazione

```bash
# Se esegui dalla macchina offline stessa
ansible-playbook playbooks/openshift_airgap.yml -i inventory_local.yml --tags install

# Output atteso:
# PLAY [PHASE 2 - Offline install and setup] *****************************
#
# TASK [install : Install required packages] ******************************
# changed: [localhost]
#
# TASK [install : Copy files from external disk] **************************
# changed: [localhost]
#
# TASK [install : Setup mirror registry] **********************************
# changed: [localhost]
#
# TASK [install : Load images into registry] ******************************
# changed: [localhost]
#
# PLAY RECAP **************************************************************
# localhost : ok=X changed=Y unreachable=0 failed=0

# Tempo stimato: 30-60 minuti
```

### 4.3 Verifica registry installato

```bash
# Sulla macchina offline
podman ps
# Dovresti vedere container del registry

# Test registry
curl -k https://localhost:8443/v2/_catalog
# Output: {"repositories":[...]}
```

## Step 5: Fase DNS (Macchina Offline)

```bash
# Esegui configurazione DNS
ansible-playbook playbooks/openshift_airgap.yml -i inventory_local.yml --tags bind

# Output atteso:
# PLAY [PHASE 3 - Configure DNS (BIND) for OpenShift] ********************
#
# TASK [bind : Install BIND packages] *************************************
# changed: [localhost]
#
# TASK [bind : Configure BIND named.conf] **********************************
# changed: [localhost]
#
# TASK [bind : Create forward zone file] ***********************************
# changed: [localhost]
#
# TASK [bind : Create reverse zone file] ***********************************
# changed: [localhost]
#
# TASK [bind : Start and enable named service] *****************************
# changed: [localhost]
#
# TASK [bind : Verify DNS configuration] ***********************************
# ok: [localhost]
#
# TASK [bind : Test DNS resolution for API] ********************************
# ok: [localhost]
#
# PLAY RECAP ***************************************************************
# localhost : ok=X changed=Y unreachable=0 failed=0

# Tempo stimato: 10-15 minuti
```

## Step 6: Verifica DNS

```bash
# Sulla macchina offline (192.168.69.6)

# 1. Verifica servizio named
systemctl status named
# Output: active (running)

# 2. Test risoluzione API
dig @localhost api.ocp.disco.local +short
# Output: 192.168.69.6

# 3. Test risoluzione API-INT
dig @localhost api-int.ocp.disco.local +short
# Output: 192.168.69.6

# 4. Test wildcard apps
dig @localhost test.apps.ocp.disco.local +short
# Output: 192.168.69.6

# 5. Test risoluzione master
dig @localhost master-0.ocp.disco.local +short
# Output: 192.168.69.11

# 6. Test record SRV etcd
dig @localhost _etcd-server-ssl._tcp.ocp.disco.local SRV
# Output: dovrebbe mostrare record SRV per etcd-0, etcd-1, etcd-2

# 7. Test reverse lookup
dig @localhost -x 192.168.69.11 +short
# Output: master-0.ocp.disco.local.

# 8. Verifica configurazione
named-checkconf
# Nessun output = OK

# 9. Verifica zone forward
named-checkzone ocp.disco.local /var/named/ocp.disco.local.zone
# Output: zone ocp.disco.local/IN: loaded serial XXXXX
#         OK

# 10. Verifica zone reverse
named-checkzone 69.168.192.in-addr.arpa /var/named/69.168.192.in-addr.arpa.zone
# Output: zone 69.168.192.in-addr.arpa/IN: loaded serial XXXXX
#         OK
```

## Step 7: Test DNS dagli altri nodi

```bash
# Su ogni nodo del cluster (bootstrap, master, worker)

# Configura /etc/resolv.conf per usare il bastion come DNS
cat > /etc/resolv.conf << EOF
search ocp.disco.local disco.local
nameserver 192.168.69.6
EOF

# Test da ogni nodo
ping -c 2 api.ocp.disco.local
ping -c 2 api-int.ocp.disco.local
nslookup master-0.ocp.disco.local

# Tutti i test devono funzionare
```

## Step 8: Riepilogo e Prossimi Passi

### Verifica Finale

```bash
# Checklist completamento:
# ✅ Registry locale funzionante
# ✅ Immagini OCP caricate
# ✅ DNS configurato e funzionante
# ✅ Tutti i record DNS corretti
# ✅ Risoluzione DNS da tutti i nodi

# Mostra configurazione attuale
echo "=== CONFIGURAZIONE COMPLETATA ==="
echo "Registry: $(hostname):8443"
echo "DNS Server: 192.168.69.6"
echo "Cluster Domain: ocp.disco.local"
echo "API Endpoint: api.ocp.disco.local:6443"
echo "Apps Wildcard: *.apps.ocp.disco.local"
```

### Prossimi Passi per OpenShift

```bash
# 1. Crea install-config.yaml
cat > install-config.yaml << EOF
apiVersion: v1
baseDomain: disco.local
compute:
- name: worker
  replicas: 2
controlPlane:
  name: master
  replicas: 3
metadata:
  name: ocp
networking:
  clusterNetwork:
  - cidr: 10.128.0.0/14
    hostPrefix: 23
  networkType: OVNKubernetes
  serviceNetwork:
  - 172.30.0.0/16
platform:
  none: {}
pullSecret: '$(cat /opt/ocp_mirror/pull_secret.json)'
sshKey: '$(cat ~/.ssh/id_rsa.pub)'
imageContentSources:
- mirrors:
  - bastion.disco.local:8443/ocp4/openshift4
  source: quay.io/openshift-release-dev/ocp-release
- mirrors:
  - bastion.disco.local:8443/ocp4/openshift4
  source: quay.io/openshift-release-dev/ocp-v4.0-art-dev
additionalTrustBundle: |
$(cat /opt/ocp_mirror/quay-rootCA/rootCA.pem | sed 's/^/  /')
EOF

# 2. Genera manifests
openshift-install create manifests --dir=/opt/ocp-install/

# 3. Genera ignition configs
openshift-install create ignition-configs --dir=/opt/ocp-install/

# 4. Avvia installazione
# - Avvia bootstrap node con bootstrap.ign
# - Avvia master nodes con master.ign
# - Avvia worker nodes con worker.ign

# 5. Monitora installazione
openshift-install wait-for bootstrap-complete --dir=/opt/ocp-install/ --log-level=info

# 6. Dopo bootstrap complete
openshift-install wait-for install-complete --dir=/opt/ocp-install/ --log-level=info
```

## Troubleshooting Durante l'Esecuzione

### Errore: "Variables not defined"

```bash
# Problema: Le variabili non vengono caricate
# Soluzione: Usa inventory_local.yml invece di localhost,

# ❌ SBAGLIATO
ansible-playbook playbooks/openshift_airgap.yml -i localhost, --connection=local --tags bind

# ✅ CORRETTO
ansible-playbook playbooks/openshift_airgap.yml -i inventory_local.yml --tags bind
```

### Errore DNS: "connection refused"

```bash
# Verifica che named sia avviato
systemctl status named

# Se non è avviato
systemctl start named
systemctl enable named

# Verifica firewall
firewall-cmd --list-services | grep dns
# Se non presente
firewall-cmd --permanent --add-service=dns
firewall-cmd --reload
```

### Errore: "Failed to load images"

```bash
# Verifica che i file siano stati copiati
ls -lh /mnt/airgap_disk/

# Verifica spazio disco
df -h

# Verifica permessi
chmod -R 755 /opt/ocp_mirror/
```

## Timing Reale

Basato su esecuzione reale:

```
Step 1-2: Download (macchina online)       → 2-4 ore
Step 3: Trasferimento fisico               → variabile
Step 4: Install (macchina offline)         → 45 minuti
Step 5: DNS configuration                  → 5 minuti
Step 6-7: Test e verifica                  → 15 minuti
────────────────────────────────────────────────────────
TOTALE (escl. trasferimento):              → 3-5 ore
```

## Conclusione

A questo punto hai:
- ✅ Registry locale con tutte le immagini OCP
- ✅ DNS configurato correttamente
- ✅ Infrastruttura pronta per installazione OpenShift

Puoi procedere con l'installazione del cluster OpenShift!

Per ulteriori dettagli, consulta:
- [Readme.md](Readme.md) - Documentazione completa
- [QUICK_START.md](QUICK_START.md) - Riferimento comandi
- [WORKFLOW.md](WORKFLOW.md) - Diagrammi di flusso

