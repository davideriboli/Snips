---
title: Ottimizzazione GNOME per Leggibilità e Comfort Visivo (EndeavourOS)
aliases:
  - GNOME E-Ink Comfort
  - Leggibilità GNOME Arch
tags:
  - linux
  - endeavouros
  - gnome
  - ergonomia
  - manualistica
sistema: EndeavourOS (Arch Linux)
ambiente: GNOME (Wayland / Libadwaita)
stato: verificato
---

# Ottimizzazione GNOME per Leggibilità e Comfort Visivo

> [!abstract] Principi fondamentali
> L'obiettivo di questa configurazione non è imitare un tema retro, ma massimizzare la leggibilità e ridurre l'affaticamento oculare evitando gli estremi di contrasto:
>
> * Il **bianco puro** (`#FFFFFF`) abbaglia la retina.
> * Il **nero assoluto** con testo bianco accentua l'effetto *halation* (alone luminoso attorno ai caratteri).
> * Agire tramite `gsettings`, `fontconfig` e variabili CSS native di Libadwaita garantisce piena stabilità sugli aggiornamenti di una rolling release come EndeavourOS.

---

## 1. Tipografia ad alta leggibilità e scala del testo

Utilizzare font con glifi disambiguati (distinzione netta tra `I`, `l`, `1` e `0`, `O`) e aumentare leggermente la scala del testo senza ricorrere al *fractional scaling* di Wayland (che può sfocare le app XWayland).

### Installazione dei font

```bash
sudo pacman -S otf-atkinson-hyperlegible ttf-ibm-plex

# Opzionale (da AUR) per la versione Next che include anche la variante Mono:
# yay -S ttf-atkinson-hyperlegible-next
```

### Applicazione impostazioni GNOME

```bash
gsettings set org.gnome.desktop.interface font-name 'Atkinson Hyperlegible 11'
gsettings set org.gnome.desktop.interface document-font-name 'Atkinson Hyperlegible 11'
gsettings set org.gnome.desktop.interface monospace-font-name 'IBM Plex Mono 11'
gsettings set org.gnome.desktop.interface text-scaling-factor 1.15
```

> [!check] Verifica
> Eseguire `gsettings get org.gnome.desktop.interface text-scaling-factor` (output atteso: `1.15`).

---

## 2. Calibrazione rendering Fontconfig / FreeType

Allineare il rendering subpixel sia a livello di GNOME che di Fontconfig (per coprire anche browser, terminali e app Qt) evitando aloni colorati (*color fringing*).

### Configurazione per monitor LCD standard (1080p/1440p, matrice RGB)

```bash
gsettings set org.gnome.desktop.interface font-antialiasing 'rgba'
gsettings set org.gnome.desktop.interface font-hinting 'slight'

mkdir -p ~/.config/fontconfig/conf.d
ln -sf /etc/fonts/conf.avail/11-lcdfilter-default.conf ~/.config/fontconfig/conf.d/
ln -sf /usr/share/fontconfig/conf.avail/10-sub-pixel-rgb.conf ~/.config/fontconfig/conf.d/
fc-cache -fv
```

> [!warning] Eccezione per pannelli OLED, HiDPI (4K) o verticali
> Su layout subpixel non standard il rendering RGB peggiora la nitidezza. In questi casi usare:
>
> ```bash
> gsettings set org.gnome.desktop.interface font-antialiasing 'grayscale'
> ln -sf /usr/share/fontconfig/conf.avail/10-sub-pixel-none.conf ~/.config/fontconfig/conf.d/
> fc-cache -fv
> ```

### Verifica Fontconfig

```bash
fc-match -v sans-serif | grep -E "hintstyle|rgba|lcdfilter"
```

> [!check] Output atteso (LCD RGB)
>
> ```text
> hintstyle: 1(i)(w)   # slight
> rgba: 1(i)(w)        # rgb (oppure 5 per none/grayscale)
> lcdfilter: 1(i)(w)   # lcddefault
> ```
>
> *Nota: chiudere e riaprire la sessione GNOME affinché tutti i processi recepiscano le modifiche.*

---

## 3. Palette "Carta Calda" e Barra Superiore Scura (GTK4 / GTK3)

Sovrascrivere le variabili colore ufficiali di Libadwaita per sostituire il bianco freddo con un tono carta opaco (`#F4F1EA`) e il nero puro con un antracite profondo (`#232323`), abbinando una barra superiore scura in antracite caldo (`#2B2A27`) con testo color carta (`#F4F1EA`).

### 1. Assicurarsi di essere in modalità chiara

```bash
gsettings set org.gnome.desktop.interface color-scheme 'default'
```

### 2. Creare il file CSS per Libadwaita / GTK4

```bash
mkdir -p ~/.config/gtk-4.0
cat << 'EOF' > ~/.config/gtk-4.0/gtk.css
:root {
  --window-bg-color: #f4f1ea;
  --window-fg-color: #232323;
  --view-bg-color: #f8f5ef;
  --view-fg-color: #1f1f1f;
  --headerbar-bg-color: #2b2a27;
  --headerbar-fg-color: #f4f1ea;
  --headerbar-backdrop-color: #3d3b37;
  --sidebar-bg-color: #ece8de;
  --sidebar-fg-color: #232323;
  --sidebar-backdrop-color: #f1ede4;
  --card-bg-color: #fbf9f4;
  --card-fg-color: #232323;
  --popover-bg-color: #f8f5ef;
  --popover-fg-color: #232323;
  --accent-bg-color: #3d5a6c;
  --accent-fg-color: #f8f5ef;
}

/* Applica la barra scura anche alle top-bar "flat" di Libadwaita (es. Nautilus) */
headerbar,
toolbarview > .top-bar {
  background-color: var(--headerbar-bg-color);
  color: var(--headerbar-fg-color);
  box-shadow: none;
}

headerbar:backdrop,
toolbarview > .top-bar:backdrop {
  background-color: var(--headerbar-backdrop-color);
  color: #c9c4ba;
}

/* Mantiene leggibili i menu a tendina (popover) aperti dalla barra superiore */
headerbar popover,
toolbarview > .top-bar popover {
  color: var(--popover-fg-color);
}
EOF
```

### 3. Estendere la barra scura alle app GTK3 (opzionale)

```bash
mkdir -p ~/.config/gtk-3.0
cat << 'EOF' > ~/.config/gtk-3.0/gtk.css
headerbar,
.titlebar {
  background-color: #2b2a27;
  background-image: none;
  color: #f4f1ea;
  border-color: #1f1e1c;
}

headerbar:backdrop,
.titlebar:backdrop {
  background-color: #3d3b37;
  color: #c9c4ba;
}

headerbar popover,
.titlebar popover {
  color: #232323;
}
EOF
```

### 4. Estendere il CSS alle app Flatpak (opzionale)

```bash
flatpak override --user --filesystem=xdg-config/gtk-4.0:ro --filesystem=xdg-config/gtk-3.0:ro
```

> [!check] Verifica
> Riavviare Nautilus da terminale per verificare l'assenza di errori `Gtk-WARNING`, la barra superiore scura, i menu popover leggibili e il colore d'accento blu ardesia (`#3d5a6c`):
>
> ```bash
> nautilus -q && nautilus
> ```

---

## 4. Tema Icone Gruvbox Plus e Cartelle Grigie

Il set **Gruvbox Plus** elimina i colori saturi e fosforescenti in favore di pigmenti caldi e opachi.

### Installazione e attivazione

```bash
yay -S gruvbox-plus-icon-theme
gsettings set org.gnome.desktop.interface icon-theme 'Gruvbox-Plus-Light'
```

### Cambio colore cartelle su `grey`

Salvare lo script `folders-color-chooser.sh` in `~/.local/bin/folders-color-chooser.sh` e renderlo eseguibile:

```bash
mkdir -p ~/.local/bin
chmod +x ~/.local/bin/folders-color-chooser.sh
```

Applicare il colore grigio e aggiornare la cache delle icone:

```bash
# Se installato da AUR (in /usr/share/icons/):
sudo ~/.local/bin/folders-color-chooser.sh -c grey
sudo gtk-update-icon-cache -f -t /usr/share/icons/Gruvbox-Plus-Dark
sudo gtk-update-icon-cache -f -t /usr/share/icons/Gruvbox-Plus-Light

# Riavvia Nautilus per applicare subito le modifiche
nautilus -q && nautilus &
```

> [!note] Nota sugli aggiornamenti AUR
> `Gruvbox-Plus-Light` eredita le cartelle da `Gruvbox-Plus-Dark` (motivo per cui lo script punta a `Gruvbox-Plus-Dark`). Dopo ogni aggiornamento del pacchetto AUR, rilanciare `sudo ~/.local/bin/folders-color-chooser.sh -c grey`.

### Codice dello script `folders-color-chooser.sh`

```bash
#!/bin/bash
set -euo pipefail
IFS=$'\n\t'

colors="black blue caramel citron firebrick gold green grey highland jade lavender lime olive orange pistachio plasma pumpkin purple red rust sapphire tomato violet white yellow"
default_color="plasma"
icon_pack_theme="Gruvbox-Plus-Dark"

help() {
  printf "Folders color chooser

Current color: $(current_color "-")

Usage:
  ${0##*/} [-c | --color=<color>] [-C | --reset-color]
  ${0##*/} [-h | --help]
  ${0##*/} [-l | --list]

Options:
  -c, --color=<color>   set the new folders color
  -C, --reset-color     reset folder color to ${default_color}
  -h, --help            show this help
  -l, --list            list available colors
"
}

# Browse icons directories in this order:
# - $XDG_DATA_HOME/icons (defaults to $HOME/.local/share/icons)
# - $HOME/.icons (for backwards compatibility)
# - $XDG_DATA_DIRS/icons (defaults to /usr/local/share/icons:/usr/share/icons)
icon_pack_path() {
  if [[ -d "${XDG_DATA_HOME:-"${HOME}/.local/share"}/icons/${icon_pack_theme}" ]]; then
    echo "${XDG_DATA_HOME:-"${HOME}/.local/share"}/icons/${icon_pack_theme}"
  elif [[ -d "${HOME}/.icons/${icon_pack_theme}" ]]; then
    echo "${HOME}/.icons/${icon_pack_theme}"
  else
    data_dirs=$(echo "${XDG_DATA_DIRS:-"/usr/local/share:/usr/share"}" | tr ":" "\n")
    for path in $data_dirs; do
      if [[ -d "${path%%/}/icons/${icon_pack_theme}" ]]; then
        echo "${path%%/}/icons/${icon_pack_theme}"
        break
      fi
    done
  fi
}

scalable_places_directory() {
  if [[ -d "$(icon_pack_path)" ]]; then
    echo "$(icon_pack_path)/places/scalable"
  fi
}

current_color() {
  if [[ -z "$(scalable_places_directory)" ]]; then
    if [[ "$#" -gt 0 ]]; then
      echo "$1"
    fi
    return 0
  fi

  readlink "$(scalable_places_directory)/folder.svg" | cut --delimiter "-" --fields 2 | cut --delimiter "." --fields 1
}

folders_color=""

while getopts cChl-: OPT; do
  if [ "$OPT" = "-" ]; then   # long option: reformulate OPT and OPTARG
    OPT="${OPTARG%%=*}"       # extract long option name
    OPTARG="${OPTARG#"$OPT"}" # extract long option argument (may be empty)
    OPTARG="${OPTARG#=}"      # if long option argument, remove assigning `=`
  else
    OPTARG=""
  fi
  case "$OPT" in
    -)
      break ;;
    c | color)
      if [ -z "${OPTARG}" ]; then
        if [[ "$#" -gt 1 ]]; then
          shift ; folders_color="$1"
        else
          echo "Missing value for '${OPT}' option. Please provide a color." >&2
          echo "Available colors are:"
          echo "${colors}"
          exit 1
        fi
      else
        folders_color="${OPTARG}"
      fi ;;
    C | reset-color)
      folders_color="${default_color}" ;;
    h | help)
      help
      exit ;;
    l | list)
      echo "Available colors are:"
      echo "${colors}"
      exit ;;
    \? )
      exit 2 ;;  # bad short option (error reported via getopts)
  esac
done
shift $((OPTIND-1)) # remove parsed options and args from $@ list

if [[ "$#" -gt 0 ]]; then
  echo "Unknown argument: $1" >&2
  exit 1
fi

if [[ -z "${folders_color}" ]]; then
  help
  exit
fi

if [[ ! -d "$(icon_pack_path)" ]]; then
  echo "Icon pack path not found. Abort." >&2
  exit 1
fi

if [[ ! -d "$(scalable_places_directory)" ]]; then
  echo "Folder icons not found. Abort." >&2
  exit 1
fi

if [[ "${folders_color}" == "$(current_color)" ]]; then
  echo "No changes. It's already ${folders_color}."
  exit
fi

if [[ -f "$(scalable_places_directory)/folder-${folders_color}.svg" ]]; then
  old_folders_color="$(current_color)"

  pushd "$(scalable_places_directory)" 1>/dev/null
  for i in $(realpath "*-${folders_color}*.svg"); do
    filename="${i##*/}"

    case "${filename}" in
      "bookmarks-${folders_color}.svg")
        ln -sfn "${filename}" "folder-bookmark.svg"
        ;;

      *)
        ln -sfn "${filename}" "${filename/-${folders_color}/}"
        ;;
    esac
  done
  popd 1>/dev/null

  echo "Changed from ${old_folders_color} to ${folders_color}."
else
  echo "Invalid color: ${folders_color}"
  echo "Please peak one of:"
  echo "${colors}"
  exit 1
fi
```

---

## 5. Temperatura colore, motion e pulizia visiva

Ridurre la luce blu residua e rimuovere le animazioni cinetiche che affaticano la messa a fuoco.

```bash
# Luce notturna attiva tutto il giorno su temperatura morbida (4800K)
gsettings set org.gnome.settings-daemon.plugins.color night-light-enabled true
gsettings set org.gnome.settings-daemon.plugins.color night-light-schedule-automatic false
gsettings set org.gnome.settings-daemon.plugins.color night-light-schedule-from 0.0
gsettings set org.gnome.settings-daemon.plugins.color night-light-schedule-to 24.0
gsettings set org.gnome.settings-daemon.plugins.color night-light-temperature 4800

# Disattiva animazioni e mantieni visibili le barre di scorrimento
gsettings set org.gnome.desktop.interface enable-animations false
gsettings set org.gnome.desktop.interface overlay-scrolling false
```

> [!tip] Accorgimenti ambientali e desktop
> * **Sfondo desktop:** usare un colore solido opaco o uno sfondo a basso contrasto in tonalità pietra/pergamena.
> * **Estensione utile:** *Night Light Toggle* per cambiare rapidamente temperatura tra giorno (4800K) e sera (3800K).
> * **Luminosità hardware:** regolare il monitor affinché il bianco a schermo non sia più luminoso di un foglio di carta reale illuminato nella stanza.

---

## 6. Browser, Terminale ed Editor

Per mantenere coerenza visiva nelle applicazioni usate più a lungo:

* **Browser (Firefox / Chromium):**
  * Usare l'estensione *Dark Reader* impostata in **modalità Light** con filtro *Seppia* al 10–15% e luminosità al 92–95%.
  * Sfruttare la *Modalità Lettura* di Firefox con sfondo seppia e font Atkinson Hyperlegible.
* **Terminale ed Editor:**
  * Adottare palette a basso abbagliamento: **Solarized Light**, **Gruvbox Light Soft** o **Flexoki Light**.
  * Aumentare leggermente l'interlinea (`1.25` – `1.35`).

---

## 7. Ripristino rapido (Rollback)

Per annullare le modifiche principali in qualsiasi momento:

```bash
# Rimuove la palette carta calda e le barre scure
rm -f ~/.config/gtk-4.0/gtk.css ~/.config/gtk-3.0/gtk.css

# Rimuove le personalizzazioni Fontconfig
rm -f ~/.config/fontconfig/conf.d/11-lcdfilter-default.conf
rm -f ~/.config/fontconfig/conf.d/10-sub-pixel-*.conf
fc-cache -fv

# Ripristina icone, animazioni e scala testo
gsettings reset org.gnome.desktop.interface icon-theme
gsettings reset org.gnome.desktop.interface enable-animations
gsettings reset org.gnome.desktop.interface overlay-scrolling
gsettings reset org.gnome.desktop.interface text-scaling-factor
```