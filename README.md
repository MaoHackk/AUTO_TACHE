# 🤖 Automatisations Linux — Ubuntu/Debian

Deux scripts shell pour automatiser la maintenance et la surveillance de ton système.

---

## 📦 Contenu

| Script | Description |
|--------|-------------|
| `auto_update.sh` | Mise à jour automatique du système toutes les 24h |
| `network_alert.sh` | Alerte Discord quand un nouvel appareil rejoint le réseau |

---

## 1️⃣ Mise à jour automatique (toutes les 24h)

### Ce que ça fait
- Détecte automatiquement la distribution (Debian/Ubuntu, Fedora, Arch, openSUSE)
- Met à jour tous les paquets
- Supprime les paquets inutiles et nettoie le cache
- Enregistre un log horodaté dans `~/.local/share/auto_update/`
- Conserve les 30 derniers logs
- Notification bureau + alerte si redémarrage requis

### Script — `auto_update.sh`

```bash
#!/bin/bash
# ============================================================
#  auto_update.sh — Mise à jour automatique du système Linux
#  Fonctionne avec : Debian / Ubuntu / Fedora / Arch / openSUSE
# ============================================================

LOG_DIR="$HOME/.local/share/auto_update"
LOG_FILE="$LOG_DIR/update_$(date +%Y-%m-%d).log"
MAX_LOGS=30
NOTIFY=true
REBOOT_IF_NEEDED=false

RED='\033[0;31m'; GREEN='\033[0;32m'; YELLOW='\033[1;33m'
BLUE='\033[0;34m'; CYAN='\033[0;36m'; NC='\033[0m'

log() {
    local level="$1"; shift
    local msg="$*"
    local ts; ts=$(date '+%Y-%m-%d %H:%M:%S')
    echo "[$ts] [$level] $msg" | tee -a "$LOG_FILE"
    case "$level" in
        INFO)  echo -e "${CYAN}[INFO]${NC}  $msg" ;;
        OK)    echo -e "${GREEN}[OK]${NC}    $msg" ;;
        WARN)  echo -e "${YELLOW}[WARN]${NC}  $msg" ;;
        ERROR) echo -e "${RED}[ERROR]${NC} $msg" ;;
    esac
}

notify() {
    $NOTIFY && command -v notify-send &>/dev/null && \
        notify-send --urgency=low --icon=system-software-update "$1" "$2" 2>/dev/null
}

detect_distro() {
    if   command -v apt-get &>/dev/null; then echo "debian"
    elif command -v dnf     &>/dev/null; then echo "fedora"
    elif command -v pacman  &>/dev/null; then echo "arch"
    elif command -v zypper  &>/dev/null; then echo "opensuse"
    else echo "unknown"; fi
}

cleanup_logs() {
    local count; count=$(ls -1 "$LOG_DIR"/update_*.log 2>/dev/null | wc -l)
    if [ "$count" -gt "$MAX_LOGS" ]; then
        ls -1t "$LOG_DIR"/update_*.log | tail -n +"$((MAX_LOGS + 1))" | xargs rm -f
        log INFO "Anciens logs supprimés (conservé : $MAX_LOGS)"
    fi
}

update_debian() {
    log INFO "Mise à jour (Debian/Ubuntu)..."
    sudo apt-get update -qq                        && log OK  "Index mis à jour"
    sudo apt-get upgrade -y                        && log OK  "Paquets mis à niveau"
    sudo apt-get dist-upgrade -y                   && log OK  "Mise à niveau complète"
    sudo apt-get autoremove -y --purge             && log OK  "Paquets inutiles supprimés"
    sudo apt-get autoclean -y                      && log OK  "Cache nettoyé"
    if [ -f /var/run/reboot-required ]; then
        log WARN "Redémarrage requis !"
        notify "Mise à jour" "Redémarrage requis pour appliquer les changements."
        $REBOOT_IF_NEEDED && { log WARN "Redémarrage dans 60 s..."; sleep 60; sudo reboot; }
    fi
}

update_fedora() {
    log INFO "Mise à jour (Fedora/RHEL)..."
    sudo dnf upgrade --refresh -y                  && log OK "Paquets mis à niveau"
    sudo dnf autoremove -y                         && log OK "Paquets inutiles supprimés"
    sudo dnf clean all                             && log OK "Cache nettoyé"
}

update_arch() {
    log INFO "Mise à jour (Arch Linux)..."
    sudo pacman -Syu --noconfirm                   && log OK "Paquets mis à jour"
    sudo pacman -Sc --noconfirm                    && log OK "Cache nettoyé"
    if command -v yay &>/dev/null; then
        yay -Syu --noconfirm                       && log OK "Paquets AUR mis à jour"
    fi
}

update_opensuse() {
    log INFO "Mise à jour (openSUSE)..."
    sudo zypper refresh                            && log OK "Dépôts rafraîchis"
    sudo zypper update -y                          && log OK "Paquets mis à jour"
    sudo zypper clean --all                        && log OK "Cache nettoyé"
}

main() {
    mkdir -p "$LOG_DIR"
    echo "" >> "$LOG_FILE"
    log INFO "====== Début de la mise à jour automatique ======"
    log INFO "Hostname : $(hostname) | Kernel : $(uname -r)"

    if ! sudo -n true 2>/dev/null; then
        log ERROR "Droits sudo requis sans mot de passe (NOPASSWD)."
        exit 1
    fi

    notify "Mise à jour" "Démarrage de la mise à jour automatique…"

    local distro; distro=$(detect_distro)
    log INFO "Distribution détectée : $distro"

    case "$distro" in
        debian)   update_debian   ;;
        fedora)   update_fedora   ;;
        arch)     update_arch     ;;
        opensuse) update_opensuse ;;
        *)
            log ERROR "Distribution non reconnue."
            exit 1
        ;;
    esac

    log OK "====== Mise à jour terminée avec succès ======"
    notify "Mise à jour" "Système mis à jour avec succès ✓"
    cleanup_logs
}

main "$@"
```

### Installation — commandes dans l'ordre

```bash
# 1. Rendre exécutable et copier
chmod +x auto_update.sh
sudo cp auto_update.sh /usr/local/bin/auto_update.sh

# 2. Créer le service systemd
sudo nano /etc/systemd/system/auto-update.service
```

Colle dans le fichier :
```
[Unit]
Description=Mise à jour automatique
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/auto_update.sh
User=root
```

```bash
# 3. Créer le timer systemd
sudo nano /etc/systemd/system/auto-update.timer
```

Colle dans le fichier :
```
[Unit]
Description=Timer 24h

[Timer]
OnCalendar=*-*-* 03:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
# 4. Activer
sudo systemctl daemon-reload
sudo systemctl enable --now auto-update.timer

# 5. Vérifier
systemctl list-timers auto-update.timer
```

---

## 2️⃣ Alerte Discord — Nouvel appareil réseau

### Ce que ça fait
- Scanne le réseau local toutes les 5 minutes via `arp-scan`
- Détecte tout nouvel appareil (IP, adresse MAC, fabricant, hostname, OS)
- Envoie une alerte sur Discord via webhook
- Mémorise les appareils connus pour n'alerter qu'une seule fois

### Prérequis — créer un webhook Discord

1. Ouvre Discord → ton serveur → une chaîne texte
2. ⚙️ Paramètres de la chaîne → **Intégrations** → **Webhooks** → **Nouveau webhook**
3. Copie l'URL du webhook

### Script — `network_alert.sh`

```bash
#!/bin/bash
WEBHOOK="METS_TON_WEBHOOK_ICI"   # <-- remplace par ton URL Discord
KNOWN_FILE="/var/lib/network_alert/known_devices.txt"
mkdir -p /var/lib/network_alert

sudo arp-scan --localnet 2>/dev/null | grep -E "([0-9]{1,3}\.){3}" | while read line; do
    IP=$(echo $line | awk '{print $1}')
    MAC=$(echo $line | awk '{print $2}')
    VENDOR=$(echo $line | awk '{$1=$2=""; print $0}' | xargs)

    if ! grep -q "$MAC" "$KNOWN_FILE" 2>/dev/null; then
        echo "$MAC" >> "$KNOWN_FILE"
        HOSTNAME=$(nmap -sn $IP 2>/dev/null | grep "Nmap scan" | awk '{print $5}')
        OS=$(nmap -O $IP 2>/dev/null | grep "OS details" | cut -d: -f2 | xargs)
        [ -z "$OS" ] && OS="Inconnu"
        [ -z "$HOSTNAME" ] && HOSTNAME="Inconnu"

        curl -s -X POST "$WEBHOOK" \
          -H "Content-Type: application/json" \
          -d "{\"embeds\":[{\"title\":\"🚨 Nouvel appareil détecté !\",\"color\":16711680,\"fields\":[{\"name\":\"IP\",\"value\":\"$IP\",\"inline\":true},{\"name\":\"MAC\",\"value\":\"$MAC\",\"inline\":true},{\"name\":\"Fabricant\",\"value\":\"$VENDOR\",\"inline\":true},{\"name\":\"Hostname\",\"value\":\"$HOSTNAME\",\"inline\":true},{\"name\":\"OS\",\"value\":\"$OS\",\"inline\":true}]}]}"
    fi
done
```

### Installation — commandes dans l'ordre

```bash
# 1. Installer les dépendances
sudo apt-get install -y nmap arp-scan curl

# 2. Créer le script (colle le contenu ci-dessus en remplaçant le webhook)
sudo nano /usr/local/bin/network_alert.sh

# 3. Rendre exécutable
sudo chmod +x /usr/local/bin/network_alert.sh

# 4. Créer le service systemd
sudo nano /etc/systemd/system/network-alert.service
```

Colle dans le fichier :
```
[Unit]
Description=Alerte nouvel appareil réseau

[Service]
Type=oneshot
ExecStart=/usr/local/bin/network_alert.sh
User=root
```

```bash
# 5. Créer le timer systemd
sudo nano /etc/systemd/system/network-alert.timer
```

Colle dans le fichier :
```
[Unit]
Description=Scan réseau toutes les 5 min

[Timer]
OnBootSec=1min
OnUnitActiveSec=5min

[Install]
WantedBy=timers.target
```

```bash
# 6. Activer
sudo systemctl daemon-reload
sudo systemctl enable --now network-alert.timer

# 7. Tester manuellement
sudo rm /var/lib/network_alert/known_devices.txt  # reset appareils connus
sudo /usr/local/bin/network_alert.sh
```

---

## 🛠️ Commandes utiles

```bash
# Voir les timers actifs
systemctl list-timers

# Lancer la mise à jour manuellement
sudo /usr/local/bin/auto_update.sh

# Lancer le scan réseau manuellement
sudo /usr/local/bin/network_alert.sh

# Voir les logs de mise à jour
journalctl -u auto-update.service -n 50

# Voir les logs d'alerte réseau
journalctl -u network-alert.service -n 50

# Désactiver la mise à jour automatique
sudo systemctl disable --now auto-update.timer

# Désactiver l'alerte réseau
sudo systemctl disable --now network-alert.timer

# Réinitialiser les appareils connus (force une nouvelle alerte)
sudo rm /var/lib/network_alert/known_devices.txt
```

---

## 📋 Compatibilité

| Distro | Mise à jour auto | Alerte réseau |
|--------|-----------------|---------------|
| Ubuntu / Debian | ✅ | ✅ |
| Fedora / RHEL | ✅ | ✅ |
| Arch Linux | ✅ | ✅ |
| openSUSE | ✅ | ✅ |
