# Quick Start Guide

Guida rapida all'uso del progetto Ansible Disconnected per OpenShift.

## Comandi Principali

### 1. Test Configurazione
```bash
# Verifica che le variabili siano caricate correttamente
ansible-playbook playbooks/test_vars.yml -i inventory_local.yml
```

### 2. Download (su macchina online)
```bash
# Scarica pacchetti e immagini OpenShift
ansible-playbook playbooks/openshift_airgap.yml -i inventory.yml --tags download
```

### 3. Installazione (su macchina offline)
```bash
# Installa OpenShift e registry locale
ansible-playbook playbooks/openshift_airgap.yml -i inventory_local.yml --tags install
```

### 4. Configurazione DNS (su macchina offline)
```bash
# Configura BIND per OpenShift
ansible-playbook playbooks/openshift_airgap.yml -i inventory_local.yml --tags bind
```

### 5. Installazione + DNS completa (su macchina offline)
```bash
# Esegui tutto in una volta
ansible-playbook playbooks/openshift_airgap.yml -i inventory_local.yml --tags install,bind
```

## Differenze tra i metodi

### ✅ METODO CORRETTO: inventory_local.yml
```bash
ansible-playbook playbooks/openshift_airgap.yml -i inventory_local.yml --tags install,bind
```

**Vantaggi:**
- ✅ Carica automaticamente `group_vars/bastion_offline.yml`
- ✅ Carica automaticamente `group_vars/dns_config.yml`
- ✅ Localhost associato al gruppo `bastion_offline`
- ✅ Funziona come previsto

### ⚠️ METODO ALTERNATIVO: -i localhost,
```bash
ansible-playbook playbooks/openshift_airgap.yml -i localhost, --connection=local --tags install,bind
```

**Limitazioni:**
- ⚠️ NON carica automaticamente le group_vars
- ⚠️ Localhost NON è associato a nessun gruppo
- ✅ Funziona tramite `vars_files` nel playbook (fallback)
- ⚠️ Meno flessibile

## Workflow Completo

### Macchina Online (con internet)

1. Modifica `inventory.yml` con l'IP della macchina online
2. Modifica `group_vars/bastion_online.yml` se necessario
3. Esegui download:
   ```bash
   ansible-playbook playbooks/openshift_airgap.yml -i inventory.yml --tags download
   ```
4. Trasferisci i file sulla macchina offline

### Macchina Offline (disconnessa)

1. Assicurati che i file siano stati trasferiti
2. Modifica `group_vars/bastion_offline.yml` con le tue configurazioni
3. Modifica `group_vars/dns_config.yml` con gli IP dei nodi
4. Test variabili:
   ```bash
   ansible-playbook playbooks/test_vars.yml -i inventory_local.yml
   ```
5. Installa OpenShift:
   ```bash
   ansible-playbook playbooks/openshift_airgap.yml -i inventory_local.yml --tags install
   ```
6. Configura DNS:
   ```bash
   ansible-playbook playbooks/openshift_airgap.yml -i inventory_local.yml --tags bind
   ```

## File da Modificare

Prima di iniziare, personalizza questi file:

1. **inventory.yml** - IP degli host remoti (se li usi)
2. **group_vars/bastion_online.yml** - Configurazione per fase download
3. **group_vars/bastion_offline.yml** - Configurazione per fase install
4. **group_vars/dns_config.yml** - IP dei nodi del cluster OpenShift

## Verifica DNS

Dopo aver configurato BIND, testa:

```bash
# Test risoluzione API
dig @localhost api.ocp.disco.local

# Test risoluzione apps wildcard
dig @localhost test.apps.ocp.disco.local

# Test reverse lookup
dig @localhost -x 192.168.69.11

# Test record SRV etcd
dig @localhost _etcd-server-ssl._tcp.ocp.disco.local SRV

# Verifica configurazione
named-checkconf
systemctl status named
```

## Troubleshooting

### Variabili non caricate
```bash
# Verifica che inventory_local.yml sia usato
ansible-playbook playbooks/test_vars.yml -i inventory_local.yml

# Controlla che localhost sia nel gruppo giusto
ansible-inventory -i inventory_local.yml --list
```

### DNS non funziona
```bash
# Controlla sintassi
named-checkconf

# Controlla zone
named-checkzone ocp.disco.local /var/named/ocp.disco.local.zone

# Controlla log
journalctl -u named -f

# Restart servizio
systemctl restart named
```

### Firewall blocca DNS
```bash
# Abilita DNS nel firewall
firewall-cmd --permanent --add-service=dns
firewall-cmd --reload
```

## Note Importanti

- ⚠️ Usa sempre `inventory_local.yml` per esecuzione locale
- ⚠️ Configura DNS PRIMA di installare OpenShift
- ⚠️ Assicurati che i file scaricati siano trasferiti completamente
- ⚠️ Verifica che gli IP in `dns_config.yml` siano corretti

