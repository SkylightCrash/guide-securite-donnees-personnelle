# 02 — Sécurisation des appareils et des réseaux

## Introduction

Avoir des mots de passe solides ne suffit pas si l'appareil que vous utilisez (ordinateur, smartphone, tablette) ou le réseau sur lequel vous naviguez est compromis. Vos appareils contiennent directement vos sessions actives, vos photos, vos documents et souvent l'accès à votre messagerie.

Sécuriser son environnement matériel et réseau repose sur quelques réglages simples qui ferment les portes d'entrée les plus courantes.

---

## 1. Maintenir ses systèmes et logiciels à jour

Les mises à jour ne servent pas uniquement à ajouter de nouvelles fonctionnalités : elles corrigent surtout des **failles de sécurité** découvertes dans votre système d'exploitation (Windows, macOS, Linux, Android, iOS) ou dans vos applications.

Lorsqu'une faille est rendue publique et corrigée par un éditeur, des attaquants analysent le correctif pour cibler rapidement les appareils qui n'ont pas encore été mis à jour.

- **Activez les mises à jour automatiques** sur votre ordinateur, votre smartphone et votre navigateur web.
- **N'ignorez pas les redémarrages demandés :** tant que l'appareil n'a pas redémarré, certains correctifs critiques ne sont pas appliqués.
- **Supprimez les logiciels inutilisés :** moins vous avez d'applications installées, moins vous exposez votre appareil à d'éventuelles vulnérabilités.

---

## 2. Verrouiller et chiffrer ses appareils

En cas de perte ou de vol de votre téléphone ou de votre ordinateur portable, deux protections empêchent un tiers d'accéder à vos fichiers :

### Le verrouillage d'écran

- Utilisez un **code PIN d'au moins 6 chiffres** ou un mot de passe alphanumérique sur votre smartphone (évitez les schémas simples visibles aux traces sur l'écran ou les codes évidents comme `0000` ou `1234`).
- Activez le **verrouillage automatique rapide** (après 30 secondes à 2 minutes d'inactivité) et la biométrie (empreinte, reconnaissance faciale) en complément.
- Désactivez l'affichage du contenu des notifications (notamment les codes SMS) sur l'écran verrouillé.

### Le chiffrement complet du disque

Sans chiffrement, il suffit de démonter le disque dur d'un ordinateur volé et de le brancher sur une autre machine pour lire tous vos documents, même sans connaître votre mot de passe Windows ou macOS.

Le chiffrement rend vos données totalement illisibles sans votre mot de passe ou votre clé de déchiffrement :

- **Windows :** **BitLocker** (disponible nativement sur Windows Pro, ou *Chiffrement de l'appareil* sur Windows Famille).
- **macOS :** **FileVault** (activable dans *Réglages Système > Confidentialité et sécurité*).
- **Linux :** **LUKS** (proposé directement lors de l'installation du système).
- **Android et iOS :** activé par défaut dès lors qu'un code de verrouillage est défini.

```mermaid
flowchart LR
    A["Appareil perdu ou volé"] --> B{"Disque chiffré + verrouillage fort ?"}
    B -- "Oui" --> C["Données illisibles et inaccessiblessans le code de déverrouillage"]
    B -- "Non" --> D["Extraction directe des fichierset accès aux sessions ouvertes"]
```

> 💡 **Visuel suggéré (`assets/02-chiffrement-disque.png`) :** *capture d'écran des paramètres de chiffrement (BitLocker ou FileVault) montrant l'état « Activé ».*

---

## 3. Sécuriser sa connexion sur les réseaux Wi-Fi

### À la maison (box internet)

- Changez le **mot de passe d'administration** de votre box internet (celui qui permet d'accéder à son interface de configuration, souvent écrit sur l'étiquette sous la box).
- Vérifiez que votre réseau Wi-Fi utilise le protocole de sécurité **WPA2** ou **WPA3** (jamais WEP, qui est obsolète et cassable en quelques secondes).

### Sur les Wi-Fi publics (gares, hôtels, cafés, aéroports)

Un réseau Wi-Fi public ouvert est partagé avec des dizaines d'inconnus, et un attaquant peut créer un faux point d'accès portant un nom rassurant (ex. `Free_WiFi_Gare`) pour intercepter le trafic.

- **Privilégiez le partage de connexion 4G/5G** de votre téléphone dès que vous devez consulter votre banque, vos impôts ou vos e-mails.
- Vérifiez systématiquement la présence du **`https://`** (et du cadenas) dans la barre d'adresse de votre navigateur : cela garantit que les échanges entre votre appareil et le site sont chiffrés.
- Désactivez la **connexion automatique aux réseaux Wi-Fi ouverts** ainsi que le Bluetooth et le partage de proximité (AirDrop, Partage à proximité) lorsque vous ne les utilisez pas.
- **À propos des VPN :** un VPN fiable chiffre votre trafic sur un Wi-Fi public et masque votre adresse IP aux sites visités, mais il ne vous protège pas contre le phishing, les malwares ou les mots de passe faibles.

---

## 4. Contrôler les permissions des applications mobiles

De nombreuses applications demandent l'accès à des données dont elles n'ont pas besoin pour fonctionner (localisation permanente, contacts, micro, galerie photo) afin de les revendre à des courtiers en données (*data brokers*).

- **Téléchargez uniquement depuis les boutiques officielles** (Google Play Store, Apple App Store) et évitez les fichiers d'installation trouvés sur des sites tiers (`.apk` inconnus).
- **Appliquez le principe du moindre privilège :** une application de lampe torche ou de calculatrice n'a aucune raison d'accéder à votre position GPS ou à vos contacts.
- Choisissez l'option **« Uniquement lorsque l'application est active »** pour la localisation et le micro.
- Faites un tri trimestriel dans vos réglages (*Confidentialité > Gestionnaire d'autorisations*) et supprimez les applications que vous n'utilisez plus.

---

## 📚 Ressources pour aller plus loin

- **[CNIL — Sécuriser son smartphone et sa tablette](https://www.cnil.fr/fr/securiser-son-smartphone-les-bons-reflexes)** : guide pratique pour configurer les permissions et le verrouillage mobile.
- **[Cybermalveillance.gouv.fr — Wi-Fi public : quels sont les risques et comment s'en protéger ?](https://www.cybermalveillance.gouv.fr/tous-nos-contents/bonnes-pratiques/wifi-public-risques-protection)** : fiches réflexes sur l'usage des réseaux sans fil.
- **[ANSSI — Recommandations sur le nomadisme numérique](https://cyber.gouv.fr/publications/recommandations-sur-le-nomadisme-numerique)** : bonnes pratiques pour les déplacements avec ordinateur portable et smartphone.

---

## En résumé — Les 3 réflexes à appliquer dès aujourd'hui

1. **Activez les mises à jour automatiques** sur tous vos appareils et redémarrez régulièrement.
2. **Vérifiez que le chiffrement du disque est actif** sur votre ordinateur et utilisez un code d'au moins 6 chiffres sur votre téléphone.
3. **Basculez sur votre 4G/5G** pour les opérations sensibles en déplacement et nettoyez les permissions inutiles de vos applications.

---

⬅️ [Chapitre précédent : Authentification et gestion des accès](./01-authentification.md) | ➡️ [Chapitre suivant : Hygiène numérique et confidentialité en ligne](./03-hygiene-numerique.md)
