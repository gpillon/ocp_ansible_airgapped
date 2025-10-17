# Indice Documentazione - Ansible Disconnected OpenShift

Indice completo della documentazione del progetto.

## 📚 Documentazione Principale

### [Readme.md](Readme.md) - Documentazione Completa
Documentazione dettagliata del progetto con:
- Descrizione completa delle fasi
- Struttura del progetto
- Configurazione dettagliata
- Istruzioni d'uso complete
- Configurazione DNS dettagliata
- Troubleshooting
- Riferimenti

**Usa questo quando:** Hai bisogno di capire tutto il progetto in dettaglio.

### [QUICK_START.md](QUICK_START.md) - Guida Rapida
Riferimento veloce con:
- Comandi pronti all'uso
- Workflow step-by-step
- Differenze tra metodi di esecuzione
- Verifica DNS
- Troubleshooting rapido

**Usa questo quando:** Conosci già il progetto e ti servono i comandi.

### [WORKFLOW.md](WORKFLOW.md) - Diagramma di Flusso
Visualizzazione del processo completo con:
- Diagrammi ASCII delle fasi
- Timeline stimata
- Architettura DNS risultante
- Checklist pre-installazione
- Prossimi passi

**Usa questo quando:** Vuoi una visione d'insieme del processo.

### [EXAMPLE_RUN.md](EXAMPLE_RUN.md) - Esempio Pratico
Esempio completo di esecuzione dall'inizio alla fine con:
- Scenario reale con IP di esempio
- Comandi esatti da eseguire step-by-step
- Output attesi per ogni comando
- Test e verifiche ad ogni passo
- Troubleshooting durante l'esecuzione

**Usa questo quando:** Vuoi seguire un esempio pratico completo.

## 📁 File di Configurazione

### Inventory Files

| File | Scopo | Quando Usarlo |
|------|-------|---------------|
| `inventory.yml` | Host remoti (online/offline separati) | Esecuzione da macchina di controllo |
| `inventory_local.yml` | Localhost come bastion_offline | Esecuzione locale sulla macchina offline |

### Variables Files

| File | Contenuto | Fase |
|------|-----------|------|
| `group_vars/bastion_online.yml` | Config per download (OCP version, paths) | Fase 1 - Download |
| `group_vars/bastion_offline.yml` | Config per install (registry, paths) | Fase 2 - Install |
| `group_vars/dns_config.yml` | Config DNS (cluster name, IPs nodi) | Fase 3 - DNS |
| `host_vars/localhost.yml` | Override per localhost | Opzionale |

## 🎭 Playbooks

| Playbook | Scopo | Tag Disponibili |
|----------|-------|-----------------|
| `playbooks/openshift_airgap.yml` | Playbook principale per tutte le fasi | `download`, `install`, `bind`, `dns` |
| `playbooks/test_vars.yml` | Test caricamento variabili | - |

## 🎪 Roles

### Role: download
**Path:** `roles/download/`
**Scopo:** Scarica pacchetti e immagini OCP su macchina online
**File principali:**
- `tasks/main.yaml` - Task di download

### Role: install
**Path:** `roles/install/`
**Scopo:** Installa registry e carica immagini su macchina offline
**File principali:**
- `tasks/main.yaml` - Task di installazione

### Role: bind
**Path:** `roles/bind/`
**Scopo:** Configura BIND DNS per OpenShift cluster
**File principali:**
- `defaults/main.yml` - Variabili default DNS
- `tasks/main.yaml` - Task configurazione BIND
- `templates/named.conf.j2` - Template configurazione BIND
- `templates/forward-zone.j2` - Template zona DNS forward
- `templates/reverse-zone.j2` - Template zona DNS reverse
- `templates/resolv.conf.j2` - Template resolv.conf
- `handlers/main.yml` - Handler restart BIND

## 🚀 Comandi Rapidi

```bash
# Test configurazione
ansible-playbook playbooks/test_vars.yml -i inventory_local.yml

# Download (online)
ansible-playbook playbooks/openshift_airgap.yml -i inventory.yml --tags download

# Install (offline)
ansible-playbook playbooks/openshift_airgap.yml -i inventory_local.yml --tags install

# DNS (offline)
ansible-playbook playbooks/openshift_airgap.yml -i inventory_local.yml --tags bind

# Install + DNS (offline)
ansible-playbook playbooks/openshift_airgap.yml -i inventory_local.yml --tags install,bind
```

## 📋 Checklist di Setup

### Fase 1: Preparazione
- [ ] Leggi [Readme.md](Readme.md) per capire il progetto
- [ ] Esamina [WORKFLOW.md](WORKFLOW.md) per il flusso completo
- [ ] Prepara macchina online e offline
- [ ] Installa Ansible

### Fase 2: Configurazione
- [ ] Copia e modifica `inventory.yml` per i tuoi host
- [ ] Personalizza `group_vars/bastion_online.yml`
- [ ] Personalizza `group_vars/bastion_offline.yml`
- [ ] Personalizza `group_vars/dns_config.yml` con gli IP dei nodi
- [ ] Testa con `playbooks/test_vars.yml`

### Fase 3: Esecuzione
- [ ] Esegui download su macchina online
- [ ] Trasferisci file su disco esterno
- [ ] Monta disco su macchina offline
- [ ] Esegui install
- [ ] Esegui configurazione DNS
- [ ] Verifica DNS funzionante
- [ ] Procedi con installazione OpenShift

## 🔍 Dove Trovare Cosa

### Ho bisogno di...
- **Capire il progetto**: [Readme.md](Readme.md) - Sezione "Descrizione"
- **Vedere la struttura**: [Readme.md](Readme.md) - Sezione "Struttura del progetto"
- **Configurare DNS**: [Readme.md](Readme.md) - Sezione "Configurazione DNS Dettagliata"
- **Comandi veloci**: [QUICK_START.md](QUICK_START.md)
- **Visualizzare il flusso**: [WORKFLOW.md](WORKFLOW.md)
- **Testare la config**: `playbooks/test_vars.yml`
- **Modificare IP dei nodi**: `group_vars/dns_config.yml`
- **Modificare versione OCP**: `group_vars/bastion_online.yml` e `bastion_offline.yml`
- **Vedere record DNS creati**: [Readme.md](Readme.md) - Sezione "Record DNS creati"
- **Troubleshooting**: [Readme.md](Readme.md) - Sezione "Troubleshooting" o [QUICK_START.md](QUICK_START.md)

### Ho un problema con...
- **Variabili non caricate**: Vedi [QUICK_START.md](QUICK_START.md) - Sezione "Differenze tra i metodi"
- **DNS non funziona**: Vedi [Readme.md](Readme.md) - Sezione "Troubleshooting"
- **Errori di sintassi YAML**: Usa `ansible-playbook --syntax-check`
- **Non trovo un file**: Guarda "Struttura del progetto" in questo documento

## 🎯 Percorsi di Lettura Consigliati

### Per principianti
1. [Readme.md](Readme.md) - Leggi tutto per capire il progetto
2. [WORKFLOW.md](WORKFLOW.md) - Visualizza il processo
3. Personalizza i file di configurazione
4. [QUICK_START.md](QUICK_START.md) - Esegui i comandi

### Per utenti esperti
1. [QUICK_START.md](QUICK_START.md) - Riferimento rapido comandi
2. Personalizza `group_vars/*.yml`
3. `playbooks/test_vars.yml` - Test configurazione
4. Esegui le fasi

### Per troubleshooting
1. [QUICK_START.md](QUICK_START.md) - Sezione "Troubleshooting"
2. [Readme.md](Readme.md) - Sezione "Troubleshooting"
3. Verifica log: `journalctl -u named -f`
4. Test DNS manuale: `dig @localhost api.ocp.disco.local`

## 📊 Struttura Completa Progetto

```
ansible_disconnected/
│
├── 📄 INDEX.md                     (questo file)
├── 📄 Readme.md                    (documentazione completa)
├── 📄 QUICK_START.md               (guida rapida)
├── 📄 WORKFLOW.md                  (diagrammi di flusso)
│
├── 📂 playbooks/
│   ├── openshift_airgap.yml       (playbook principale)
│   └── test_vars.yml              (test configurazione)
│
├── 📂 roles/
│   ├── 📂 download/               (fase 1)
│   │   └── tasks/main.yaml
│   ├── 📂 install/                (fase 2)
│   │   └── tasks/main.yaml
│   └── 📂 bind/                   (fase 3)
│       ├── defaults/main.yml
│       ├── tasks/main.yaml
│       ├── handlers/main.yml
│       └── templates/
│           ├── named.conf.j2
│           ├── forward-zone.j2
│           ├── reverse-zone.j2
│           └── resolv.conf.j2
│
├── 📂 group_vars/
│   ├── bastion_online.yml         (config fase 1)
│   ├── bastion_offline.yml        (config fase 2)
│   └── dns_config.yml             (config fase 3)
│
├── 📂 host_vars/
│   └── localhost.yml              (override localhost)
│
├── 📄 inventory.yml               (host remoti)
└── 📄 inventory_local.yml         (localhost)
```

## 🔗 Link Utili Esterni

- [OpenShift Documentation](https://docs.openshift.com/)
- [Ansible Documentation](https://docs.ansible.com/)
- [BIND Documentation](https://bind9.readthedocs.io/)
- [OpenShift Air-gapped Installation](https://docs.openshift.com/container-platform/latest/installing/installing_bare_metal/installing-bare-metal.html)

---

**Ultima modifica:** {{ ansible_date_time.date }}  
**Versione progetto:** 1.0  
**Ansible Required:** >= 2.9  
**Sistemi supportati:** RHEL/CentOS/Rocky Linux 8/9

