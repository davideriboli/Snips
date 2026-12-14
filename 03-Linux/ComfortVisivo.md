---
title: Ottimizzazione GNOME per Leggibilità e Comfort Visivo (EndeavourOS)
aliases:
  - GNOME E-Ink Comfort
  - Leggibilità GNOME Arch
  - Tema Carta Calda Sistema
tags:
  - linux
  - endeavouros
  - gnome
  - ergonomia
  - theming
  - manualistica
sistema: EndeavourOS (Arch Linux)
ambiente: GNOME (Wayland / Libadwaita)
stato: verificato
---

# Ottimizzazione GNOME e Applicazioni per Leggibilità e Comfort Visivo

> [!abstract] Principi fondamentali
> L'obiettivo di questa configurazione non è imitare un tema retro, ma massimizzare la leggibilità e ridurre l'affaticamento oculare evitando gli estremi di contrasto:
> * Il **bianco puro** (`#FFFFFF`) abbaglia la retina.
> * Il **nero assoluto** con testo bianco accentua l'effetto *halation* (alone luminoso attorno ai caratteri).
> * **Palette unificata "Carta Calda":**
>   * Sfondo principale: `#f4f1ea` | Area lettura/editor: `#f8f5ef`
>   * Barre laterali / campi secondari: `#ece8de` | Sfondo neutro/pietra: `#e5e0d5`
>   * Testo principale: `#232323` / `#1f1f1f`
>   * Barre superiori (headerbar / tab bar): antracite caldo `#2b2a27` (inattive `#3d3b37`) con testo `#f4f1ea`
>   * Accento e selezioni: blu ardesia opaco `#3d5a6c`

---

## 1. Tipografia ad alta leggibilità e scala del testo

Utilizzare font con glifi disambiguati (distinzione netta tra `I`, `l`, `1` e `0`, `O`) e aumentare leggermente la scala del testo senza ricorrere al *fractional scaling* di Wayland.

### Installazione e impostazioni GNOME

```bash
sudo pacman -S otf-atkinson-hyperlegible ttf-ibm-plex

# Opzionale (da AUR) per la versione Next che include anche la variante Mono:
# yay -S ttf-atkinson-hyperlegible-next

gsettings set org.gnome.desktop.interface font-name 'Atkinson Hyperlegible 11'
gsettings set org.gnome.desktop.interface document-font-name 'Atkinson Hyperlegible 11'
gsettings set org.gnome.desktop.interface monospace-font-name 'IBM Plex Mono 11'
gsettings set org.gnome.desktop.interface text-scaling-factor 1.15
```

> [!check] Verifica
> `gsettings get org.gnome.desktop.interface text-scaling-factor` deve restituire `1.15`.

---

## 2. Calibrazione rendering Fontconfig / FreeType

Allineare il rendering subpixel sia a livello di GNOME che di Fontconfig (per coprire anche browser, terminali e app Qt) evitando aloni colorati (*color fringing*).

### Monitor LCD standard (1080p/1440p, matrice RGB)

```bash
gsettings set org.gnome.desktop.interface font-antialiasing 'rgba'
gsettings set org.gnome.desktop.interface font-hinting 'slight'

mkdir -p ~/.config/fontconfig/conf.d
ln -sf /etc/fonts/conf.avail/11-lcdfilter-default.conf ~/.config/fontconfig/conf.d/
ln -sf /usr/share/fontconfig/conf.avail/10-sub-pixel-rgb.conf ~/.config/fontconfig/conf.d/
fc-cache -fv
```

> [!warning] Eccezione per pannelli OLED, HiDPI (4K) o verticali
> Su layout subpixel non standard usare:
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
> ```text
> hintstyle: 1(i)(w)   # slight
> rgba: 1(i)(w)        # rgb (oppure 5 per none/grayscale)
> lcdfilter: 1(i)(w)   # lcddefault
> ```

---

## 3. Sistema GNOME: Libadwaita (GTK4) e GTK3

### 3.1 Libadwaita / GTK4 (`~/.config/gtk-4.0/gtk.css`)

Copre Nautilus, Impostazioni, Tweaks, Text Editor, Console, Apostrophe, Papers, Loupe, Showtime, Calendar, Calculator, Clocks, Weather, Solanum, Resources, Extension Manager, System Monitor, Usage e Baobab.

```bash
gsettings set org.gnome.desktop.interface color-scheme 'default'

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

### 3.2 Completamento GTK3 (`~/.config/gtk-3.0/gtk.css`)

Copre Meld, Evince, Eye of GNOME, File Roller, Disks, GParted, GNOME Terminal, Rhythmbox, FileZilla, `pavucontrol`, `gucharmap` e la cornice di Geany.

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Adwaita'

mkdir -p ~/.config/gtk-3.0
cat << 'EOF' > ~/.config/gtk-3.0/gtk.css
/* Palette Carta Calda GTK3 — coordinata con Libadwaita */
@define-color theme_bg_color #f4f1ea;
@define-color theme_fg_color #232323;
@define-color theme_base_color #f8f5ef;
@define-color theme_text_color #1f1f1f;
@define-color theme_selected_bg_color #3d5a6c;
@define-color theme_selected_fg_color #f8f5ef;
@define-color insensitive_bg_color #ece8de;
@define-color insensitive_fg_color #8a857b;
@define-color insensitive_base_color #f4f1ea;
@define-color borders #cfc9bc;
@define-color unfocused_borders #dad4c8;
@define-color content_view_bg #f8f5ef;
@define-color text_view_bg #f8f5ef;
@define-color popover_bg_color #f8f5ef;
@define-color popover_fg_color #232323;

window,
dialog,
.background {
  background-color: #f4f1ea;
  color: #232323;
}

placessidebar,
stacksidebar,
.sidebar {
  background-color: #ece8de;
  color: #232323;
}

treeview.view,
list,
textview text {
  background-color: #f8f5ef;
  color: #1f1f1f;
}

treeview.view:selected,
list row:selected {
  background-color: #3d5a6c;
  color: #f8f5ef;
}

headerbar,
.titlebar {
  background-color: #2b2a27;
  background-image: none;
  color: #f4f1ea;
  border-color: #1f1e1c;
  box-shadow: none;
}

headerbar:backdrop,
.titlebar:backdrop {
  background-color: #3d3b37;
  color: #c9c4ba;
}

headerbar button,
.titlebar button {
  background-color: transparent;
  background-image: none;
  color: #f4f1ea;
  border-color: rgba(244, 241, 234, 0.18);
  box-shadow: none;
}

headerbar button:hover,
.titlebar button:hover {
  background-color: rgba(244, 241, 234, 0.12);
}

headerbar button:checked,
headerbar button:active,
.titlebar button:checked,
.titlebar button:active {
  background-color: #3d5a6c;
  color: #f8f5ef;
}

headerbar popover,
.titlebar popover {
  background-color: #f8f5ef;
  color: #232323;
}

headerbar popover button,
.titlebar popover button {
  color: #232323;
  border-color: transparent;
}
EOF
```

### 3.3 Estensione alle app Flatpak (opzionale)

```bash
flatpak override --user --filesystem=xdg-config/gtk-4.0:ro --filesystem=xdg-config/gtk-3.0:ro
```

---

## 4. Applicazioni Qt5 e Qt6 (`qt5ct` / `qt6ct`)

Copre Calibre (GUI, E-book Editor e E-book Viewer), Sigil, qBittorrent, Converseen, Caesium Image Compressor, Master PDF Editor 5, MControlCenter, Kindle Comic Converter, G'MIC-Qt, HP Device Manager e `qv4l2`.

```bash
sudo pacman -S qt5ct qt6ct

mkdir -p ~/.config/environment.d
cat << 'EOF' > ~/.config/environment.d/qt.conf
QT_QPA_PLATFORMTHEME=qt5ct
EOF

mkdir -p ~/.config/qt5ct/colors ~/.config/qt6ct/colors

cat << 'EOF' > ~/.config/qt5ct/colors/carta-calda.conf
[ColorScheme]
active_colors=#ff232323, #ffe9e4d8, #fffbf9f4, #fff1ede4, #ffc5bfb2, #ffd8d2c5, #ff1f1f1f, #fff8f5ef, #ff232323, #fff8f5ef, #fff4f1ea, #ffb0aa9d, #ff3d5a6c, #fff8f5ef, #ff2c4e63, #ff5c4a66, #ffece8de, #ff000000, #ff2b2a27, #fff4f1ea, #ff7c7870
disabled_colors=#ff8f8a80, #ffece8de, #fffbf9f4, #fff1ede4, #ffc8c2b5, #ffdad4c6, #ff8f8a80, #fff8f5ef, #ff8f8a80, #fff4f1ea, #fff4f1ea, #ffb0aa9d, #ffc5ced3, #ff6b675f, #ff7b8d99, #ff8e8294, #ffece8de, #ff000000, #ff2b2a27, #ffa39e93, #ffa39e93
inactive_colors=#ff232323, #ffe9e4d8, #fffbf9f4, #fff1ede4, #ffc5bfb2, #ffd8d2c5, #ff1f1f1f, #fff8f5ef, #ff232323, #fff8f5ef, #fff4f1ea, #ffb0aa9d, #ff5a7484, #fff8f5ef, #ff2c4e63, #ff5c4a66, #ffece8de, #ff000000, #ff2b2a27, #fff4f1ea, #ff7c7870
EOF

cp ~/.config/qt5ct/colors/carta-calda.conf ~/.config/qt6ct/colors/carta-calda.conf

for ver in qt5ct qt6ct; do
  cat << EOF > ~/.config/${ver}/${ver}.conf
[Appearance]
color_scheme_path=${HOME}/.config/${ver}/colors/carta-calda.conf
custom_palette=true
icon_theme=Gruvbox-Plus-Light
standard_dialogs=gtk3
style=Fusion

[Fonts]
fixed="IBM Plex Mono,11,-1,5,50,0,0,0,0,0"
general="Atkinson Hyperlegible,11,-1,5,50,0,0,0,0,0"
EOF
done
```

---

## 5. Tema Icone Gruvbox Plus e Cartelle Grigie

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

sudo ~/.local/bin/folders-color-chooser.sh -c grey
sudo gtk-update-icon-cache -f -t /usr/share/icons/Gruvbox-Plus-Dark
sudo gtk-update-icon-cache -f -t /usr/share/icons/Gruvbox-Plus-Light

nautilus -q && nautilus &
```

> [!note] Nota sugli aggiornamenti AUR
> `Gruvbox-Plus-Light` eredita le cartelle da `Gruvbox-Plus-Dark`. Dopo ogni aggiornamento di `gruvbox-plus-icon-theme` via `yay`, rilanciare `sudo ~/.local/bin/folders-color-chooser.sh -c grey`.

### Codice dello script `~/.local/bin/folders-color-chooser.sh`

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
  if [ "$OPT" = "-" ]; then
    OPT="${OPTARG%%=*}"
    OPTARG="${OPTARG#"$OPT"}"
    OPTARG="${OPTARG#=}"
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
      exit 2 ;;
  esac
done
shift $((OPTIND-1))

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

## 6. Luce Notturna, Motion e Sfondo Desktop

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

> [!tip] Accorgimenti visivi
> * **Sfondo desktop:** immagine `BlueSalus` declinata su sfondo uniforme opaco color pietra/pergamena attenuato senza texture rumorose e con simboli in antracite `#232323`.
> * **Estensione utile:** *Night Light Toggle* per commutare rapidamente tra giorno (4800K) e sera (3800K).

---

## 7. Temi Applicativi Specifici

### 7.1 Ghostty e ZSH / Powerlevel10k

#### Tema Ghostty (`~/.config/ghostty/themes/carta-calda`)

```bash
mkdir -p ~/.config/ghostty/themes
cat << 'EOF' > ~/.config/ghostty/themes/carta-calda
background = #f4f1ea
foreground = #232323
cursor-color = #3d5a6c
cursor-text = #f8f5ef
selection-background = #3d5a6c
selection-foreground = #f8f5ef

# Palette ANSI 16 colori opaca ad alto contrasto su sfondo carta
palette = 0=#232323
palette = 1=#9c413b
palette = 2=#466c4e
palette = 3=#8c6828
palette = 4=#3d5a6c
palette = 5=#6b4c70
palette = 6=#376967
palette = 7=#5a5750
palette = 8=#7c7870
palette = 9=#853530
palette = 10=#395940
palette = 11=#75561f
palette = 12=#2c4e63
palette = 13=#573c5c
palette = 14=#2b5453
palette = 15=#1f1f1f
EOF
```

#### Configurazione Ghostty (`~/.config/ghostty/config`)

```ini
clipboard-paste-protection = true
clipboard-read = ask
copy-on-select = clipboard
theme = carta-calda
font-family = MesloLGS NF
font-size = 11
adjust-cell-height = 15%
minimum-contrast = 3.5
```

#### Plugin ZSH e Powerlevel10k (`~/.zshrc`)

```zsh
# Colori ZSH calibrati per tema chiaro Carta Calda
ZSH_AUTOSUGGEST_HIGHLIGHT_STYLE='fg=#757168'
typeset -A ZSH_HIGHLIGHT_STYLES
ZSH_HIGHLIGHT_STYLES[default]='fg=black'
ZSH_HIGHLIGHT_STYLES[command]='fg=green,bold'
ZSH_HIGHLIGHT_STYLES[builtin]='fg=green,bold'
ZSH_HIGHLIGHT_STYLES[alias]='fg=green,bold'
ZSH_HIGHLIGHT_STYLES[path]='fg=blue,underline'
ZSH_HIGHLIGHT_STYLES[single-quoted-argument]='fg=yellow'
ZSH_HIGHLIGHT_STYLES[double-quoted-argument]='fg=yellow'
```
*(Per il prompt: riconfigurato con `p10k configure` scegliendo Unicode + stile Lean/Light).*

---

### 7.2 Geany (`~/.config/geany/colorschemes/carta-calda.conf`)

Attivabile in Geany da **Visualizza → Cambia schema colori → Carta Calda**.

```bash
mkdir -p ~/.config/geany/colorschemes
cat << 'EOF' > ~/.config/geany/colorschemes/carta-calda.conf
[theme_info]
name=Carta Calda
description=Palette carta calda a basso affaticamento visivo coordinata con GNOME
version=1.0
author=Davide
url=
compat=1.32;1.33;1.34;1.35;1.36;1.37;1.38;2.0;2.1

[named_styles]
default=#232323;#f8f5ef;false;false
error=#f8f5ef;#a6443e;false;false

selection=#f8f5ef;#3d5a6c;false;true
current_line=#232323;#ece8de;true;false
brace_good=#1f1f1f;#d5dfe4;true;false
brace_bad=#f8f5ef;#a6443e;true;false
margin_line_number=#636059;#ece8de;false;false
margin_folding=#636059;#ece8de;false;false
fold_symbol_highlight=#3d5a6c;#e3ded2;true;false
indent_guide=#cfc9bc;;false;false
caret=#3d5a6c;#3d5a6c;false;false
marker_line=#232323;#e5e0d5;false;false
marker_search=#1f1f1f;#d7e1e6;false;false
marker_mark=#1f1f1f;#e2decb;false;false
call_tips=#232323;#ece8de;false;false
white_space=#b8b2a6;;true;false

comment=#757168;;false;true
comment_doc=#636059;;false;true
comment_line=comment
comment_line_doc=comment_doc
comment_doc_keyword=#3d5a6c;;true;true
comment_doc_keyword_error=#9c413b;;false;true

number=#6b4c70;;false;false
number_1=number
number_2=number

type=#376967;;true;false
class=type
function=#2c4e63;;true;false
parameter=#3d5a6c;;false;true

keyword=#9c413b;;true;false
keyword_1=keyword
keyword_2=#8c6828;;true;false
keyword_3=type
keyword_4=number

identifier=#232323;;false;false
identifier_1=identifier
identifier_2=identifier
identifier_3=identifier
identifier_4=identifier

string=#466c4e;;false;false
string_1=string
string_2=#376967;;false;false
string_3=default
string_4=default
string_eol=#232323;#eedbd9;false;false
character=string
backticks=#8c6828;;false;false
here_doc=string_2

scalar=string_2
label=#8f5638;;true;false
preprocessor=#8c6828;;false;false
regex=#6b4c70;;false;false
operator=#4f4c46;;true;false
decorator=#8f5638;;false;false
other=#5a5750;;false;false
extra=#6b4c70;;false;false

tag=#3d5a6c;;true;false
tag_unknown=#9c413b;;true;false
tag_end=tag
attribute=#376967;;false;false
attribute_unknown=#9c413b;;false;false
value=string
entity=#6b4c70;;false;false

line_added=#395940;#e3ece4;false;false
line_removed=#853530;#efe0de;false;false
line_changed=#2c4e63;#dfe6eb;false;false
EOF
```

---

### 7.3 Telegram Desktop (`carta-calda-gnome.tdesktop-theme`)

Pacchetto `.tdesktop-theme` (archivio ZIP contenente `colors.tdesktop-theme` e `tiled.png` 64×64 in tinta piatta `#e5e0d5`), importabile inviando il file nei **Messaggi salvati** e cliccando **Applica tema**.

* Barra titolo e cartelle: `#2b2a27` (inattiva `#3d3b37`) con testo `#f4f1ea`
* Lista chat e intestazione chat: `#ece8de`
* Sfondo chat piatto: `#e5e0d5`
* Bolle ricevute: `#f8f5ef` | Bolle inviate: `#dfe5e8`
* Accento, chat attiva e badge: `#3d5a6c`

---

### 7.4 Google Chrome (`~/.config/chrome-carta-calda-theme`)

Caricabile da `chrome://extensions` → attiva **Modalità sviluppatore** → **Carica estensione non pacchettizzata** → seleziona `~/.config/chrome-carta-calda-theme` (deselezionare *Usa barra del titolo e bordi di sistema* dalla barra schede).

```bash
mkdir -p ~/.config/chrome-carta-calda-theme
cat << 'EOF' > ~/.config/chrome-carta-calda-theme/manifest.json
{
  "manifest_version": 3,
  "version": "1.0",
  "name": "Carta Calda GNOME",
  "description": "Tema carta calda a basso affaticamento visivo coordinato con GNOME",
  "theme": {
    "colors": {
      "frame": [43, 42, 39],
      "frame_inactive": [61, 59, 55],
      "frame_incognito": [35, 34, 32],
      "frame_incognito_inactive": [50, 48, 45],
      "toolbar": [244, 241, 234],
      "tab_text": [35, 35, 35],
      "tab_background_text": [201, 196, 186],
      "tab_background_text_inactive": [168, 163, 153],
      "bookmark_text": [35, 35, 35],
      "toolbar_button_icon": [58, 55, 50],
      "omnibox_background": [236, 232, 222],
      "omnibox_text": [31, 31, 31],
      "ntp_background": [229, 224, 213],
      "ntp_text": [35, 35, 35],
      "ntp_header": [236, 232, 222],
      "ntp_section": [248, 245, 239],
      "ntp_section_text": [35, 35, 35],
      "ntp_link": [44, 78, 99],
      "button_background": [236, 232, 222]
    },
    "tints": {
      "buttons": [0.56, 0.25, 0.32]
    }
  }
}
EOF
```

---

### 7.5 Firefox ESR (`userChrome.css` e `userContent.css`)

1. In `about:config` impostare `toolkit.legacyUserProfileCustomizations.stylesheets` su `true`.
2. In *Personalizza barra degli strumenti* deselezionare **Barra del titolo**.
3. Inserire i due fogli di stile nella sottocartella `chrome/` del profilo attivo (`~/.mozilla/firefox/fbMWNFYu.Profile 2/chrome/`):

```bash
PROFILE_DIR="$HOME/.mozilla/firefox/fbMWNFYu.Profile 2"
mkdir -p "$PROFILE_DIR/chrome"

cat << 'EOF' > "$PROFILE_DIR/chrome/userChrome.css"
/* Palette Carta Calda — Firefox ESR UI (coordinata con GNOME / Libadwaita) */
:root {
  --lwt-accent-color: #2b2a27 !important;
  --lwt-accent-color-inactive: #3d3b37 !important;
  --lwt-text-color: #c9c4ba !important;

  --toolbar-bgcolor: #f4f1ea !important;
  --toolbar-color: #232323 !important;
  --toolbar-non-lwt-bgcolor: #f4f1ea !important;
  --toolbar-non-lwt-textcolor: #232323 !important;

  --toolbar-field-background-color: #ece8de !important;
  --toolbar-field-color: #1f1f1f !important;
  --toolbar-field-border-color: #cfc9bc !important;
  --toolbar-field-focus-background-color: #f8f5ef !important;
  --toolbar-field-focus-color: #1f1f1f !important;
  --toolbar-field-focus-border-color: #3d5a6c !important;

  --lwt-selected-tab-background-color: #f4f1ea !important;
  --tab-selected-bgcolor: #f4f1ea !important;
  --tab-selected-textcolor: #1f1f1f !important;
  --chrome-content-separator-color: #cfc9bc !important;

  --arrowpanel-background: #f8f5ef !important;
  --arrowpanel-color: #232323 !important;
  --arrowpanel-border-color: #cfc9bc !important;

  --autocomplete-popup-background: #f8f5ef !important;
  --autocomplete-popup-color: #232323 !important;
  --autocomplete-popup-highlight-background: #3d5a6c !important;
  --autocomplete-popup-highlight-color: #f8f5ef !important;

  --sidebar-background-color: #ece8de !important;
  --sidebar-text-color: #232323 !important;
  --sidebar-border-color: #cfc9bc !important;

  --tabpanel-background-color: #e5e0d5 !important;
}

#navigator-toolbox {
  background-color: #2b2a27 !important;
  border-bottom: 1px solid #cfc9bc !important;
}

#navigator-toolbox:-moz-window-inactive {
  background-color: #3d3b37 !important;
}

#TabsToolbar {
  background-color: transparent !important;
  color: #c9c4ba !important;
}

.tabbrowser-tab:not([selected="true"]) {
  color: #c9c4ba !important;
}

.tabbrowser-tab:not([selected="true"]):hover .tab-background {
  background-color: rgba(244, 241, 234, 0.12) !important;
}

.tabbrowser-tab[selected="true"] .tab-background {
  background-color: #f4f1ea !important;
  box-shadow: none !important;
}

.tabbrowser-tab[selected="true"] {
  color: #1f1f1f !important;
}

#TabsToolbar .toolbarbutton-1,
.titlebar-buttonbox-container .titlebar-button {
  color: #f4f1ea !important;
  fill: currentColor !important;
}

#TabsToolbar .toolbarbutton-1:hover,
.titlebar-buttonbox-container .titlebar-button:hover {
  background-color: rgba(244, 241, 234, 0.14) !important;
}

.titlebar-buttonbox-container .titlebar-close:hover {
  background-color: #a6443e !important;
  color: #f8f5ef !important;
}

#nav-bar {
  background-color: #f4f1ea !important;
  color: #232323 !important;
  box-shadow: none !important;
}

#PersonalToolbar {
  background-color: #ece8de !important;
  color: #232323 !important;
  border-top: 1px solid #dfd9cc !important;
}

#urlbar-background {
  background-color: #ece8de !important;
  border: 1px solid #cfc9bc !important;
  box-shadow: none !important;
}

#urlbar[focused="true"] > #urlbar-background {
  background-color: #f8f5ef !important;
  border-color: #3d5a6c !important;
  box-shadow: 0 0 0 1px #3d5a6c !important;
}

#urlbar-input {
  color: #1f1f1f !important;
}

.urlbarView {
  background-color: #f8f5ef !important;
  color: #232323 !important;
}

.urlbarView-row[selected] {
  background-color: #3d5a6c !important;
  color: #f8f5ef !important;
}

menupopup,
panel {
  --panel-background: #f8f5ef !important;
  --panel-color: #232323 !important;
  --panel-border-color: #cfc9bc !important;
}
EOF

cat << 'EOF' > "$PROFILE_DIR/chrome/userContent.css"
/* Palette Carta Calda — Pagine interne Firefox ESR e Modalità Lettura */
@-moz-document url("about:home"), url("about:newtab"), url("about:blank"), url("about:privatebrowsing") {
  :root,
  body {
    background-color: #e5e0d5 !important;
    color: #232323 !important;
    --newtab-background-color: #e5e0d5 !important;
    --newtab-background-color-secondary: #f4f1ea !important;
    --newtab-text-primary-color: #232323 !important;
    --newtab-text-secondary-color: #55524b !important;
    --newtab-primary-action-background: #3d5a6c !important;
    --newtab-primary-action-background-dimmed: rgba(61, 90, 108, 0.25) !important;
    --newtab-element-hover-color: #ece8de !important;
    --newtab-border-color: #cfc9bc !important;
  }
}

@-moz-document url-prefix("about:preferences"), url-prefix("about:addons"), url-prefix("about:config"), url-prefix("about:support") {
  :root {
    --in-content-page-background: #f4f1ea !important;
    --in-content-page-color: #232323 !important;
    --in-content-box-background: #f8f5ef !important;
    --in-content-box-background-odd: #ece8de !important;
    --in-content-box-border-color: #cfc9bc !important;
    --in-content-border-color: #cfc9bc !important;
    --in-content-primary-button-background: #3d5a6c !important;
    --in-content-primary-button-background-hover: #334d5d !important;
    --in-content-primary-button-background-active: #2b414f !important;
    --in-content-primary-button-text-color: #f8f5ef !important;
    --in-content-link-color: #2c4e63 !important;
    --in-content-link-color-hover: #223e50 !important;
    --in-content-accent-color: #3d5a6c !important;
  }
}

@-moz-document url-prefix("about:reader") {
  body.sepia,
  body.light {
    background-color: #f4f1ea !important;
    color: #232323 !important;
    font-family: "Atkinson Hyperlegible", "Literata", serif !important;
  }

  body.sepia a,
  body.light a {
    color: #2c4e63 !important;
  }

  body.sepia ::selection,
  body.light ::selection {
    background-color: #3d5a6c !important;
    color: #f8f5ef !important;
  }
}
EOF
```

---

### 7.6 Mailspring (`~/.config/Mailspring/packages/carta-calda-theme`)

Attivabile in Mailspring da **Modifica → Cambia tema... → Carta Calda GNOME**.

```bash
mkdir -p ~/.config/Mailspring/packages/carta-calda-theme/styles

cat << 'EOF' > ~/.config/Mailspring/packages/carta-calda-theme/package.json
{
  "name": "carta-calda-theme",
  "theme": "ui",
  "title": "Carta Calda GNOME",
  "version": "1.0.0",
  "description": "Tema carta calda a basso affaticamento visivo coordinato con GNOME",
  "engines": {
    "mailspring": ">=1.0.0"
  }
}
EOF

cat << 'EOF' > ~/.config/Mailspring/packages/carta-calda-theme/styles/ui-variables.less
@import "base/ui-variables";

@background-primary: #f4f1ea;
@background-off-primary: #f8f5ef;
@background-secondary: #ece8de;
@background-tertiary: #e5e0d5;

@accent-primary: #3d5a6c;
@accent-primary-dark: #2b414f;

@text-color: #232323;
@text-color-subtle: #636059;
@text-color-very-subtle: #858077;
@text-color-inverse: #f8f5ef;
@text-color-inverse-subtle: #dce5ea;
@text-color-inverse-very-subtle: #b8c7d0;
@text-color-heading: #1f1f1f;
@text-color-link: #2c4e63;
@text-color-link-hover: #223e50;
@text-color-link-active: #1d3645;

@border-color-primary: #cfc9bc;
@border-color-secondary: #d8d2c5;
@border-color-tertiary: #c5bfb2;
@border-color-divider: #d8d2c5;

@toolbar-background-color: #ece8de;
@panel-background-color: #ece8de;

@source-list-bg: #2b2a27;
@source-list-active-bg: #3d5a6c;
@source-list-active-color: #f8f5ef;

@list-bg: #ece8de;
@list-border: #d8d2c5;
@list-hover-bg: #e3ded2;
@list-focused-bg: #3d5a6c;
@list-focused-color: #f8f5ef;
@list-selected-bg: #dfe5e8;
@list-selected-color: #1f1f1f;

@btn-default-bg-color: #f8f5ef;
@btn-default-text-color: #232323;
@btn-emphasis-bg-color: #3d5a6c;
@btn-emphasis-text-color: #f8f5ef;

@component-active-color: #3d5a6c;
@component-active-bg: #3d5a6c;

@background-color-selected: #dfe5e8;
@background-color-info: #dfe6eb;
@background-color-success: #e3ece4;
@background-color-warning: #efe8d5;
@background-color-error: #efe0de;

@text-color-info: #2c4e63;
@text-color-success: #395940;
@text-color-warning: #75561f;
@text-color-error: #853530;
EOF

cat << 'EOF' > ~/.config/Mailspring/packages/carta-calda-theme/styles/index.less
@import "ui-variables";

.account-sidebar,
.account-sidebar .outline-view {
  background-color: #2b2a27 !important;
  color: #c9c4ba;
}

.account-sidebar .outline-view .heading {
  color: #9e998e;
}

.account-sidebar .outline-view .item {
  color: #d6d1c6;
}

.account-sidebar .outline-view .item:hover {
  background-color: #3d3b37;
  color: #f4f1ea;
}

.account-sidebar .outline-view .item.selected {
  background-color: #3d5a6c;
  color: #f8f5ef;
}

.account-sidebar .outline-view .item img.content-mask {
  background-color: #c9c4ba;
}

.account-sidebar .outline-view .item.selected img.content-mask {
  background-color: #f8f5ef;
}

.sheet-toolbar {
  background-color: #ece8de;
  border-bottom: 1px solid #cfc9bc;
}

.thread-list .list-item {
  background-color: #f4f1ea;
  border-bottom: 1px solid #dfd9cc;
}

.thread-list .list-item.unread {
  background-color: #f8f5ef;
}

.thread-list .list-item:hover {
  background-color: #e9e4d8;
}

.thread-list .list-item.focused,
.thread-list .list-item.selected {
  background-color: #3d5a6c;
  color: #f8f5ef;
}

#message-list,
.message-list-wrap {
  background-color: #f4f1ea;
}

.message-item-wrap .message-item-white-wrap {
  background-color: #f8f5ef;
  border: 1px solid #d5cfc2;
  box-shadow: none;
}

.composer-inner-wrap {
  background-color: #f8f5ef;
  border: 1px solid #cfc9bc;
}
EOF
```

---

### 7.7 Foliate (`~/.config/com.github.johnfactotum.Foliate/themes/`)

Selezionabili dal menu **Aa** dentro Foliate (consigliati font *Atkinson Hyperlegible* o *Literata*, interlinea `1.4`–`1.5`).

```bash
mkdir -p ~/.config/com.github.johnfactotum.Foliate/themes

cat << 'EOF' > ~/.config/com.github.johnfactotum.Foliate/themes/carta-calda.json
{
  "label": "Carta Calda",
  "light": {
    "fg": "#232323",
    "bg": "#f4f1ea",
    "link": "#2c4e63",
    "selection": "#3d5a6c"
  },
  "dark": {
    "fg": "#d8d3c8",
    "bg": "#232220",
    "link": "#7ea2b8",
    "selection": "#3d5a6c"
  }
}
EOF

cat << 'EOF' > ~/.config/com.github.johnfactotum.Foliate/themes/pietra-riposante.json
{
  "label": "Pietra Riposante",
  "light": {
    "fg": "#232323",
    "bg": "#e5e0d5",
    "link": "#2c4e63",
    "selection": "#3d5a6c"
  },
  "dark": {
    "fg": "#d8d3c8",
    "bg": "#1e1d1b",
    "link": "#7ea2b8",
    "selection": "#3d5a6c"
  }
}
EOF
```

---

## 8. Ripristino rapido (Rollback di sistema)

Per annullare le modifiche principali a GNOME, Fontconfig e Qt in qualsiasi momento:

```bash
# Rimuove CSS GTK4/GTK3 e configurazione Qt
rm -f ~/.config/gtk-4.0/gtk.css ~/.config/gtk-3.0/gtk.css
rm -f ~/.config/environment.d/qt.conf
rm -rf ~/.config/qt5ct ~/.config/qt6ct

# Rimuove personalizzazioni Fontconfig
rm -f ~/.config/fontconfig/conf.d/11-lcdfilter-default.conf
rm -f ~/.config/fontconfig/conf.d/10-sub-pixel-*.conf
fc-cache -fv

# Ripristina icone, tema GTK, animazioni e scala testo
gsettings reset org.gnome.desktop.interface icon-theme
gsettings reset org.gnome.desktop.interface gtk-theme
gsettings reset org.gnome.desktop.interface enable-animations
gsettings reset org.gnome.desktop.interface overlay-scrolling
gsettings reset org.gnome.desktop.interface text-scaling-factor
```