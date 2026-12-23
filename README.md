[![Test](https://github.com/escalate/myclient/actions/workflows/test.yml/badge.svg?branch=master&event=push)](https://github.com/escalate/myclient/actions/workflows/test.yml)

# My Client

... is managed with make

## Requirements

- OS: Ubuntu 26.04 LTS

## Secrets

- All secrets or stored in a separate directory named `~/secrets/`
- Make sure `~/secrets/` directory exists before bootstrapping the system

## Bootstrap

- To bootstrap a blank system just run the following command

```bash
curl --silent --show-error --location https://raw.githubusercontent.com/escalate/myclient/master/scripts/bootstrap.sh | bash
```

## Home directory

- Copy backup archives manually from NAS to local client

- Extract all backup archives

```bash
cd [RESTOREDIR]
find . -name "*.tar.bz2" -type f -exec tar xvjf {} \;
```

- Move content of extracted archives to corresponding home directory equivalents e.g. ~/Documents

```bash
rm -rf ~/Documents/
mv [RESTOREDIR]/Documents ~/Documents/
```

## Manual settings

### Files - Location bookmarks

- Open Files
  - Other Locations -> smb://...
  - Right click -> Add Bookmark

### Gnome Shell - Extensions

- Open Google Chrome
  - Install [GNOME Shell-Integration](https://chrome.google.com/webstore/detail/gnome-shell-integration/gphhapmejobijbbhgpjhcjognlahblep) addon
  - Install [GNOME Extensions](https://extensions.gnome.org)
    - [Caffeine](https://extensions.gnome.org/extension/517/caffeine/)
    - [Frippery Move Clock](https://extensions.gnome.org/extension/2/move-clock/)
    - [Notification Banner Position](https://extensions.gnome.org/extension/4105/notification-banner-position/)

### VirtualBox

#### Extension Pack

- Download [Extension Pack](https://www.virtualbox.org/wiki/Downloads)
- Import .vbox-extpack file
  - File -> Tools -> Extension Pack Manager

#### Restore VMs

- Machine -> Add...
- Open .vbox file

## License

MIT
