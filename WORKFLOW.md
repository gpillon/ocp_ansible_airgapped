# Workflow Completo OpenShift Airgap

Diagramma di flusso per il setup completo di OpenShift in ambiente air-gapped.

## Panoramica delle Fasi

```
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────┐
│  FASE 1         │      │  TRASFERIMENTO   │      │  FASE 2 & 3     │
│  Download       │─────▶│  FISICO          │─────▶│  Install + DNS  │
│  (Online)       │      │  (USB/Disco)     │      │  (Offline)      │
└─────────────────┘      └──────────────────┘      └─────────────────┘
```

## Dettaglio Fase 1: Download (Macchina Online)

```
┌───────────────────────────────────────────────────────┐
│  MACCHINA CON INTERNET                                │
│                                                       │
│  1. Configura inventory.yml                          │
│     ├─ Define host online                            │
│     └─ Set ansible_host IP                           │
│                                                       │
│  2. Configura group_vars/bastion_online.yml          │
│     ├─ OCP version: 4.17.16                          │
│     ├─ Architecture: x86_64                          │
│     └─ Working directory                             │
│                                                       │
│  3. Esegui download                                  │
│     $ ansible-playbook \                             │
│         playbooks/openshift_airgap.yml \             │
│         -i inventory.yml \                           │
│         --tags download                              │
│                                                       │
│  4. Output:                                          │
│     /opt/ocp_airgap/                                 │
│     ├─ mirror_files/                                 │
│     │  ├─ immagini container OCP                     │
│     │  ├─ operator catalogs                          │
│     │  └─ metadata                                   │
│     ├─ oc client binary                              │
│     ├─ openshift-install binary                      │
│     └─ pull_secret.json                              │
│                                                       │
└───────────────────────────────────────────────────────┘
          │
          │ Trasferisci su disco esterno/USB
          ▼
┌───────────────────────────────────────────────────────┐
│  DISCO ESTERNO / USB                                  │
│  /mnt/airgap_disk/                                    │
│  └─ [tutti i file scaricati]                         │
└───────────────────────────────────────────────────────┘
```

## Dettaglio Fase 2: Installazione (Macchina Offline)

```
┌───────────────────────────────────────────────────────┐
│  MACCHINA OFFLINE (AIR-GAPPED)                        │
│                                                       │
│  1. Monta disco esterno                              │
│     $ mount /dev/sdb1 /mnt/airgap_disk               │
│                                                       │
│  2. Configura group_vars/bastion_offline.yml         │
│     ├─ offline_disk: /mnt/airgap_disk                │
│     ├─ mirror_root: /opt/ocp_mirror                  │
│     ├─ local_registry IP                             │
│     └─ ocp_version                                   │
│                                                       │
│  3. Test variabili (opzionale)                       │
│     $ ansible-playbook \                             │
│         playbooks/test_vars.yml \                    │
│         -i inventory_local.yml                       │
│                                                       │
│  4. Esegui installazione                             │
│     $ ansible-playbook \                             │
│         playbooks/openshift_airgap.yml \             │
│         -i inventory_local.yml \                     │
│         --tags install                               │
│                                                       │
│  5. Cosa viene fatto:                                │
│     ├─ Installa Podman/utilities                     │
│     ├─ Copia file da /mnt/airgap_disk                │
│     ├─ Installa Mirror Registry                      │
│     ├─ Carica immagini nel registry                  │
│     └─ Configura certificati                         │
│                                                       │
└───────────────────────────────────────────────────────┘
```

## Dettaglio Fase 3: Configurazione DNS (Macchina Offline)

```
┌───────────────────────────────────────────────────────┐
│  STESSA MACCHINA OFFLINE                              │
│                                                       │
│  1. Configura group_vars/dns_config.yml              │
│     ├─ cluster_name: ocp                             │
│     ├─ base_domain: disco.local                      │
│     ├─ dns_server_ip: 192.168.69.6                   │
│     └─ Nodi del cluster:                             │
│        ├─ bootstrap: 192.168.69.10                   │
│        ├─ master-0: 192.168.69.11                    │
│        ├─ master-1: 192.168.69.12                    │
│        ├─ master-2: 192.168.69.13                    │
│        ├─ worker-0: 192.168.69.21                    │
│        └─ worker-1: 192.168.69.22                    │
│                                                       │
│  2. Esegui configurazione DNS                        │
│     $ ansible-playbook \                             │
│         playbooks/openshift_airgap.yml \             │
│         -i inventory_local.yml \                     │
│         --tags bind                                  │
│                                                       │
│  3. Cosa viene fatto:                                │
│     ├─ Installa BIND packages                        │
│     ├─ Configura /etc/named.conf                     │
│     ├─ Crea zona forward: ocp.disco.local            │
│     ├─ Crea zona reverse                             │
│     ├─ Record DNS:                                   │
│     │  ├─ A records (nodi)                           │
│     │  ├─ api.ocp.disco.local                        │
│     │  ├─ api-int.ocp.disco.local                    │
│     │  ├─ *.apps.ocp.disco.local                     │
│     │  └─ SRV records (etcd)                         │
│     ├─ Configura firewall                            │
│     ├─ Start named service                           │
│     └─ Valida configurazione                         │
│                                                       │
│  4. Test DNS                                         │
│     $ dig @localhost api.ocp.disco.local             │
│     $ dig @localhost test.apps.ocp.disco.local       │
│     $ systemctl status named                         │
│                                                       │
└───────────────────────────────────────────────────────┘
```

## Esecuzione Combinata (Fase 2 + 3)

```
┌───────────────────────────────────────────────────────┐
│  MACCHINA OFFLINE                                     │
│                                                       │
│  Esegui entrambe le fasi insieme:                    │
│                                                       │
│  $ ansible-playbook \                                │
│      playbooks/openshift_airgap.yml \                │
│      -i inventory_local.yml \                        │
│      --tags install,bind                             │
│                                                       │
│  Questo esegue in sequenza:                          │
│  1. Install role → Setup registry e immagini         │
│  2. Bind role → Configura DNS                        │
│                                                       │
└───────────────────────────────────────────────────────┘
```

## Architettura DNS Risultante

```
                         ┌─────────────────────┐
                         │  DNS Server (BIND)  │
                         │  192.168.69.6       │
                         │  bastion.disco.local│
                         └──────────┬──────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    │               │               │
         ┌──────────▼──────┐  ┌────▼─────┐  ┌──────▼──────┐
         │ api.ocp.disco   │  │ etcd SRV │  │ *.apps.ocp  │
         │    .local       │  │ records  │  │  .disco     │
         │   → LB          │  │          │  │   .local    │
         └─────────────────┘  └──────────┘  └─────────────┘
                │                   │               │
                │                   │               │
    ┌───────────┴────────┐    ┌────┴─────┐   ┌─────┴──────┐
    │                    │    │          │   │            │
┌───▼───┐  ┌────────┐  ┌─▼──┐ ┌─▼──┐  ┌──▼─┐ ┌──▼──┐  ┌────▼───┐
│Master0│  │Master1 │  │M-2 │ │M-0 │  │M-1 │ │M-2  │  │Worker0 │
│ .11   │  │ .12    │  │.13 │ │etcd│  │etcd│ │etcd │  │ .21    │
└───────┘  └────────┘  └────┘ └────┘  └────┘ └─────┘  └────────┘
```

## File di Configurazione Principali

```
group_vars/
├─ bastion_online.yml        → Fase 1 (download)
├─ bastion_offline.yml       → Fase 2 (install)
└─ dns_config.yml            → Fase 3 (DNS)

inventory_local.yml          → Per esecuzione locale
inventory.yml                → Per esecuzione remota

playbooks/
├─ openshift_airgap.yml      → Playbook principale
└─ test_vars.yml             → Test configurazione
```

## Checklist Pre-installazione

### Prima della Fase 1 (Online)
- [ ] Ansible installato
- [ ] Accesso internet disponibile
- [ ] Spazio disco sufficiente (>100GB)
- [ ] inventory.yml configurato
- [ ] group_vars/bastion_online.yml personalizzato

### Prima della Fase 2 (Offline)
- [ ] Disco esterno con file trasferiti
- [ ] Disco montato su /mnt/airgap_disk
- [ ] group_vars/bastion_offline.yml configurato
- [ ] Podman/container tools disponibili
- [ ] Test variabili eseguito

### Prima della Fase 3 (DNS)
- [ ] group_vars/dns_config.yml configurato
- [ ] IP dei nodi verificati
- [ ] Firewall configurato per DNS (porta 53)
- [ ] SELinux in permissive o configurato

## Timeline Stimata

```
Fase 1 - Download:     2-4 ore   (dipende da connessione)
Trasferimento:         variabile (dipende da metodo)
Fase 2 - Install:      30-60 min
Fase 3 - DNS:          10-15 min
Test e verifica:       15-30 min
─────────────────────────────────────────────────────
TOTALE (escluso trasf): 3-5.5 ore
```

## Prossimi Passi Dopo DNS

Dopo aver completato tutte le fasi, puoi procedere con:

1. **Installazione OpenShift**
   ```bash
   # Genera install-config.yaml
   # Usa il registry locale configurato
   # Specifica i nodi con gli IP configurati nel DNS
   ```

2. **Verifica DNS funzionante**
   ```bash
   # Tutti i nodi devono risolvere:
   # - api.ocp.disco.local
   # - api-int.ocp.disco.local
   # - *.apps.ocp.disco.local
   # - etcd-X.ocp.disco.local
   ```

3. **Deploy cluster**
   ```bash
   openshift-install create cluster \
     --dir=<installation_directory> \
     --log-level=info
   ```

## Riferimenti Rapidi

- **README completo**: [Readme.md](Readme.md)
- **Quick Start**: [QUICK_START.md](QUICK_START.md)
- **OpenShift Docs**: https://docs.openshift.com/

