# Sinkeo Drive — the Drive for Unraid

A folder on your Windows PC kept in sync with a share on your Unraid server, in real time, both
ways. Your files stay normal files on your share, nothing is ever silently overwritten, and
nothing depends on an online service.

## Install

1. **On Unraid**: *Apps* tab, search for **Sinkeo Drive**, *Install*. Map each share you want to
   sync under `/data` (`/mnt/user/Documents` → `/data/Documents`), never `/mnt/user` itself.
2. **On each PC**: download the installer from the
   [releases](https://github.com/renaldsouder/sinkeo-drive/releases) and run it.
3. Open the client, enter your server's address, pick a share and a folder. Done.

Ports: `8480` (web administration) and `8443` (encrypted connection used by the PCs).

## Editions

- **Free**: 1 user, 2 devices, 1 synced share, no time limit.
- **Pro**: unlimited users, devices and shares; bought once per server, checked offline.

## Support

Questions and bug reports: the [issues](https://github.com/renaldsouder/sinkeo-drive/issues) of
this repository<!-- , or the support thread on the Unraid forums: ajouter le lien à l'étape 3 -->.
Please attach the output of `unraid-drive doctor` from the PC.

---

*Français* — Sinkeo Drive synchronise en temps réel, dans les deux sens, un dossier de votre PC
Windows avec un partage de votre serveur Unraid. Vos fichiers restent des fichiers normaux sur le
partage, rien n'est jamais écrasé en silence, rien ne dépend d'un service en ligne. Installation :
onglet *Apps* d'Unraid, « Sinkeo Drive », puis l'installeur Windows des
[releases](https://github.com/renaldsouder/sinkeo-drive/releases).

---

This repository only holds the Community Applications template. Sinkeo Drive is an independent
product by Microindigo; it is not made, endorsed or supported by Lime Technology. Unraid is a
trademark of Lime Technology, Inc.
