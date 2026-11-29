# 02 — Sécurisation des appareils et des réseaux

## Introduction

Avoir des mots de passe solides ne suffit pas si l'appareil que vous utilisez (ordinateur, smartphone, tablette) ou le réseau par lequel transitent vos données est compromis. Une faille logicielle non corrigée ou un téléphone perdu sans verrouillage donne un accès direct à vos sessions déjà connectées.

---

## 1. Maintenir ses systèmes et logiciels à jour

Les mises à jour ne servent pas uniquement à ajouter de nouvelles fonctionnalités : elles corrigent surtout des **failles de sécurité** découvertes par les éditeurs et exploitées par les attaquants.

* **Activez les mises à jour automatiques** sur votre système d'exploitation (Windows, macOS, Linux, Android, iOS).
* **Mettez à jour vos navigateurs web et extensions** (Chrome, Firefox, Brave, Edge) : ce sont vos principales portes d'entrée sur internet.
* **Désinstallez les logiciels et applications inutilisés** : moins vous avez de programmes installés, plus vous réduisez votre surface d'attaque.
* **Téléchargez uniquement depuis les sources officielles** (boutiques d'applications officielles, sites des éditeurs ou dépôts vérifiés) et évitez les logiciels piratés (*cracks*), qui contiennent très souvent des logiciels malveillants.

---

## 2. Verrouillage et chiffrement des supports

En cas de perte ou de vol de votre ordinateur portable, de votre smartphone ou d'une clé USB, le **chiffrement** empêche quiconque de lire vos fichiers sans votre mot de passe ou code PIN.

```mermaid
flowchart LR
    A["Appareil perdu ou volé"] --> B{"Disque chiffré ?"}
    B -- "Non" --> C["Extraction directe du disque :<br/>fichiers, photos et sessions lisibles"]
    B -- "Oui" --> D["Données illisibles sans le mot de passe<br/>ou la clé de récupération"]
```

### Les réflexes essentiels
* **Verrouillage automatique rapide :** configurez la mise en veille avec mot de passe, code PIN long (6 chiffres minimum) ou biométrie après 1 à 5 minutes d'inactivité.
* **Chiffrement complet du disque :**
  * **Windows :** activez **BitLocker** (ou le chiffrement de l'appareil dans *Paramètres > Confidentialité et sécurité*). Sauvegardez la clé de récupération sur un support externe ou votre compte.
  * **macOS :** activez **FileVault** dans *Réglages Système > Confidentialité et sécurité*.
  * **Linux :** activez le chiffrement **LUKS** dès l'installation du système.
  * **Smartphones (iOS / Android) :** activé par défaut dès qu'un code de verrouillage est défini.
* **Clés USB et disques externes :** utilisez **VeraCrypt** (open source) pour créer des conteneurs chiffrés si vous transportez des documents sensibles (copies de pièces d'identité, sauvegardes).

---

## 3. Précautions sur les réseaux Wi-Fi publics et domestiques

Un réseau Wi-Fi ouvert (gare, café, hôtel, aéroport) est partagé avec des inconnus. Un attaquant connecté au même réseau peut tenter d'intercepter le trafic non chiffré ou de créer un faux point d'accès portant un nom trompeur (ex. `WiFi_Gratuit_Gare`).

### Bonnes pratiques en déplacement
* **Privilégiez le partage de connexion 4G/5G** de votre téléphone plutôt qu'un Wi-Fi public pour consulter votre banque ou vos comptes sensibles.
* **Vérifiez la présence du cadenas (`https://`)** dans la barre d'adresse du navigateur avant de saisir la moindre information.
* **Désactivez la connexion automatique aux réseaux Wi-Fi** et le Bluetooth lorsque vous ne les utilisez pas.
* **Utilisez un VPN fiable** uniquement si vous devez régulièrement travailler sur des Wi-Fi publics (privilégiez des fournisseurs audités et transparents plutôt que les VPN « gratuits » qui revendent souvent les données de navigation).

### Sécuriser sa box internet à la maison
* Modifiez le **mot de passe d'administration** par défaut de votre box internet.
* Vérifiez que le chiffrement Wi-Fi est réglé sur **WPA2** ou **WPA3** (jamais WEP ni ouvert).

---

## 4. Maîtriser les permissions des applications mobiles

Beaucoup d'applications gratuites collectent bien plus de données que nécessaire pour fonctionner (localisation permanente, liste de contacts, micro, caméra).

* **Appliquez le principe du moindre privilège :** n'accordez qu'aux applications qui en ont réellement besoin l'accès à votre position, vos contacts ou vos photos (une application de lampe torche ou de calculatrice n'a aucune raison d'accéder à vos contacts).
* **Choisissez « Uniquement lorsque l'application est active »** pour la géolocalisation.
* **Faites le ménage tous les 3 mois** : supprimez les applications que vous n'ouvrez plus.

---

## 📚 Ressources pour aller plus loin

* **[CNIL — Sécuriser son smartphone](https://www.cnil.fr/fr/securiser-son-smartphone)**
* **[ANSSI — Recommandations sur le nommage et la sécurisation des réseaux Wi-Fi](https://cyber.gouv.fr/)**
* **[VeraCrypt — Documentation officielle (chiffrement de fichiers et supports)](https://veracrypt.fr/)**

---

## En résumé — Les 3 réflexes à appliquer dès aujourd'hui

1. **Activez les mises à jour automatiques** sur tous vos appareils et navigateurs.
2. **Vérifiez que le chiffrement de votre disque est actif** (BitLocker, FileVault ou LUKS) et verrouillez toujours votre écran en quittant votre poste.
3. **Évitez les opérations sensibles sur un Wi-Fi public** (utilisez plutôt la 4G/5G de votre téléphone).

---

⬅️ [Chapitre précédent : Authentification](./01-authentification.md) | ➡️ [Chapitre suivant : Hygiène numérique](./03-hygiene-numerique.md)
