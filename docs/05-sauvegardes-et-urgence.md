# 05 — Sauvegardes et réflexes en cas d'incident

## Introduction

La sécurité parfaite n'existe pas : un disque dur peut tomber en panne, un téléphone peut être volé et un rançongiciel (*ransomware*) peut chiffrer vos fichiers personnels. Avoir une stratégie de sauvegarde solide et connaître les gestes d'urgence permet de transformer une catastrophe en simple contretemps.

---

## 1. Appliquer la règle de sauvegarde 3-2-1

Pour ne jamais perdre vos documents importants (photos, papiers administratifs, projets d'études, export de votre gestionnaire de mots de passe), appliquez la méthode **3-2-1** :

```mermaid
flowchart LR
    A["3 copies de vos données"] --> B["2 supports différents<br/>(ex. PC + disque dur externe)"]
    B --> C["1 copie hors-site<br/>(cloud chiffré ou chez un proche)"]
```

* **3 copies** de vos données importantes (l'original + 2 sauvegardes).
* **2 supports différents** (par exemple : le disque de votre ordinateur + un disque dur externe ou un NAS).
* **1 copie hors-site** (stockée à distance, par exemple dans un espace cloud chiffré ou sur un disque conservé dans un autre logement, afin de résister à un vol ou un incendie).

### Deux règles d'or pour que vos sauvegardes restent efficaces
1. **Débranchez le disque dur externe après la sauvegarde :** s'il reste branché en permanence à l'ordinateur, un virus ou un rançongiciel chiffrera aussi vos sauvegardes.
2. **Testez régulièrement la restauration :** une sauvegarde dont on n'a jamais vérifié l'ouverture n'est pas une garantie.

---

## 2. Que faire immédiatement en cas de compte piraté ?

Si vous constatez une connexion suspecte, un changement de mot de passe que vous n'avez pas demandé ou des messages envoyés à votre insu, agissez dans cet ordre précis :

1. **Depuis un appareil sain (non infecté)**, changez immédiatement le mot de passe du compte compromis par un mot de passe long et unique.
2. **Fermez toutes les sessions actives :** allez dans les paramètres de sécurité du compte (*Appareils connectés* / *Sessions actives*) et cliquez sur **« Déconnecter tous les appareils »** pour expulser l'intrus.
3. **Vérifiez les paramètres de récupération du compte :** assurez-vous que l'attaquant n'a pas ajouté sa propre adresse e-mail de secours, son numéro de téléphone ou une règle de transfert automatique de vos e-mails.
4. **Activez (ou réinitialisez) la double authentification (2FA)** et générez de nouveaux codes de récupération.
5. **Changez le mot de passe de tous les autres services** sur lesquels vous aviez utilisé le même mot de passe.
6. **Prévenez vos contacts** si le compte piraté (messagerie ou réseau social) a pu servir à envoyer des liens frauduleux en votre nom.

---

## 3. Que faire en cas de perte ou de vol d'un appareil ?

1. **Localisez, verrouillez ou effacez l'appareil à distance :**
   * **Android :** via *Localiser mon appareil* (`google.com/android/find`).
   * **iPhone / Mac :** via *Localiser* (`icloud.com/find`).
   * **Windows :** via votre compte Microsoft (*Localiser mon appareil*).
2. **Contactez votre opérateur téléphonique** pour bloquer la carte SIM (et déclarer le numéro IMEI en cas de vol).
3. **Changez les mots de passe des comptes critiques** qui étaient connectés sur l'appareil (boîte mail principale, banque, gestionnaire de mots de passe) et révoquez l'accès de l'appareil volé.
4. **Déposez plainte** auprès des autorités (avec le numéro de série / IMEI de l'appareil).

---

## 📚 Ressources pour aller plus loin

* **[Cybermalveillance.gouv.fr — Que faire en cas de piratage de compte ?](https://www.cybermalveillance.gouv.fr/)**
* **[ANSSI — Les sauvegardes : bonnes pratiques](https://cyber.gouv.fr/)**
* **[Cryptomator](https://cryptomator.org/)** : outil open source permettant de chiffrer vos fichiers avant de les envoyer sur un service cloud.

---

## En résumé — Les 3 réflexes à appliquer dès aujourd'hui

1. **Mettez en place la règle 3-2-1** pour vos fichiers irremplaçables et débranchez votre disque de sauvegarde après copie.
2. **En cas de piratage, déconnectez toutes les sessions actives** après avoir changé le mot de passe et vérifiez les règles de transfert d'e-mails.
3. **Notez dès maintenant le numéro IMEI de votre téléphone** (en tapant `*#06#`) dans un endroit sûr pour pouvoir le bloquer rapidement en cas de vol.

---

⬅️ [Chapitre précédent : Pièges courants](./04-pieges-courants.md) | ➡️ [Chapitre suivant : Checklist et boîte à outils](./06-checklist-et-outils.md)
