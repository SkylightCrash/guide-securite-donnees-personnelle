# 01 — Authentification et gestion des accès

## Introduction

L'authentification est le processus qui consiste à vérifier l'identité d'un utilisateur, d'un appareil ou d'un système afin de s'assurer que la personne ou l'entité qui tente d'accéder à une ressource y est bien autorisée *(source : [Malwarebytes](https://www.malwarebytes.com/fr/cybersecurity/basics/what-is-authentication))*.

C'est la **première ligne de défense** des données personnelles. Si une personne mal intentionnée détient votre mot de passe, aucune autre protection ne suffira : les systèmes se comporteront comme si l'attaquant était légitime, puisqu'il possède déjà la clé d'accès à vos données.

L'erreur n°1 de la plupart des utilisateurs est la **réutilisation d'un même mot de passe** sur plusieurs sites internet.

**Pourquoi est-ce dangereux ?**
Prenons un exemple concret : demain, un site sur lequel vous êtes inscrit (une boutique en ligne, un forum ou une application) subit une fuite de données, exposant ainsi votre adresse e-mail et votre mot de passe. Si vous avez utilisé ce même mot de passe sur un réseau social ou votre boîte mail, un attaquant pourra réutiliser ces identifiants volés pour se connecter automatiquement à vos autres comptes. C'est ce qu'on appelle un **effet domino** (ou *credential stuffing*).

```mermaid
flowchart LR
    A["Fuite de données sur un site secondaire(email + mot de passe exposés)"] --> B["Test automatique sur d'autres services(credential stuffing)"]
    B --> C{"Mot de passe réutilisé ?"}
    C -- "Oui" --> D["Prise de contrôle des autres comptes(boîte mail, réseaux sociaux, etc.)"]
    C -- "Non" --> E["Les autres comptes restent protégés"]
```

> 💡 **Visuel suggéré (`assets/01-effet-domino.png`) :** *schéma illustrant un mot de passe unique réutilisé sur trois services (boutique, réseau social, messagerie) et l'impact d'une fuite sur un seul d'entre eux.*

---

## 1. Qu'est-ce qu'un mot de passe solide ?

On pourrait penser qu'un mot de passe court avec des caractères complexes est plus sécurisé qu'un mot de passe long, mais en réalité, **c'est avant tout la longueur qui rend un mot de passe difficile à casser**.

### Pourquoi la longueur bat la complexité pure ?

Pour craquer un mot de passe, un programme automatisé (attaque par force brute ou par dictionnaire) teste des milliards de combinaisons par seconde :

- Un mot de passe court de 8 caractères, même avec des symboles comme `S0leil!2`, ne possède pas assez de combinaisons possibles et peut être retrouvé rapidement.
- À l'inverse, chaque caractère ajouté multiplie de façon exponentielle le nombre de possibilités. Une suite de 16 à 20 caractères demanderait des siècles de calcul pour être testée intégralement.

### Comment en créer un facilement ?

Il existe deux approches fiables :

1. **La chaîne aléatoire longue (14 à 20 caractères)** : mélangeant minuscules, majuscules, chiffres et symboles (ex. `k9#mP2$vL8@qR4!nX7`), générée automatiquement par un outil.
2. **La phrase secrète (*passphrase*)** : idéale pour les rares mots de passe que vous devez retenir de tête. Il suffit d'assembler 4 ou 5 mots courants sans aucun rapport entre eux, séparés par un symbole ou un chiffre (ex. `radiateur-girafe-boussole-nuage-72`). C'est très facile à mémoriser, mais extrêmement long à deviner pour une machine.

> **À éviter absolument :** les prénoms, dates de naissance, noms d'animaux, codes postaux, ou les suites simples du clavier (`azerty123`, `Soleil2026!`).

---

## 2. Utiliser un gestionnaire de mots de passe

Comme il est impossible de retenir des dizaines de mots de passe longs et différents, un **gestionnaire de mots de passe** permet de stocker tous vos identifiants dans un coffre-fort numérique chiffré.

### Comment ça fonctionne au quotidien ?

1. **Un seul mot de passe à retenir :** vous choisissez un **mot de passe maître** très solide (par exemple une phrase secrète de 5 mots) que vous n'utilisez nulle part ailleurs. C'est lui qui déverrouille votre coffre.
2. **Création automatique :** à chaque nouvelle inscription sur un site, le gestionnaire génère un mot de passe long, aléatoire et unique, puis l'enregistre.
3. **Remplissage automatique et protection anti-phishing :** lors de vos visites suivantes, l'extension remplit vos identifiants en un clic. Mieux encore : si vous cliquez par erreur sur un faux site imitant votre banque, le gestionnaire reconnaîtra que l'adresse web ne correspond pas et refusera de remplir le mot de passe.

```mermaid
flowchart TD
    M["Mot de passe maître(retenu par l'utilisateur)"] --> C["Coffre-fort chiffré(Bitwarden / KeePassXC)"]
    C --> S1["Compte 1 — mot de passe unique de 20 car."]
    C --> S2["Compte 2 — mot de passe unique de 20 car."]
    C --> S3["Compte 3 — mot de passe unique de 20 car."]
```

> 💡 **Visuel suggéré (`assets/01-gestionnaire-mdps.png`) :** *capture d'écran floutée d'un gestionnaire de mots de passe montrant un générateur de mot de passe ou le remplissage automatique sur une page de connexion.*

### Quel outil choisir ?

- **[Bitwarden](https://bitwarden.com/)** : open source, gratuit, simple à prendre en main et synchronisé entre votre ordinateur (extension navigateur) et votre téléphone ([centre d'aide Bitwarden](https://bitwarden.com/help/)).
- **[KeePassXC](https://keepassxc.org/)** : open source et 100 % hors-ligne. Vos mots de passe sont stockés dans un fichier chiffré localement sur votre ordinateur ou votre clé USB, sans jamais passer par internet ([documentation KeePassXC](https://keepassxc.org/docs/)).

---

## 3. Activer la double authentification (2FA)

La double authentification (ou authentification à deux facteurs) ajoute une **seconde vérification** après la saisie du mot de passe. Elle repose sur deux preuves différentes : *ce que vous savez* (votre mot de passe) et *ce que vous possédez* (votre téléphone ou une clé physique). Même si quelqu'un vole votre mot de passe, il restera bloqué devant cette deuxième barrière.

Toutes les méthodes de 2FA n'offrent pas le même niveau de sécurité :

- **Par SMS ou par e-mail (niveau de base) :** le site vous envoie un code temporaire. C'est mieux que de ne rien avoir, mais ce n'est pas infaillible : un e-mail peut être piraté et un numéro de téléphone peut être détourné (attaque par *SIM swapping*, où un fraudeur fait transférer votre ligne sur sa propre carte SIM).
- **Par application d'authentification — TOTP (recommandé) :** une application sur votre smartphone génère un code à 6 chiffres qui change toutes les 30 secondes, même sans connexion internet. Exemples gratuits et fiables : **[Ente Auth](https://ente.io/auth/)**, **[2FAS](https://2fas.com/)** ou **[Aegis Authenticator](https://getaegis.app/)** (Android).
- **Par clé de sécurité physique — FIDO2 (niveau maximal) :** un petit boîtier USB ou NFC (comme une **[YubiKey](https://www.yubico.com/)**) qu'il faut brancher ou approcher du téléphone pour valider la connexion. Impossible à pirater à distance.

> **Attention aux codes de récupération :** au moment où vous activez la 2FA sur un compte, le service vous affiche une liste de codes de secours à usage unique. **Notez-les sur papier ou rangez-les en lieu sûr.** Si vous perdez ou cassez votre téléphone sans avoir sauvegardé ces codes, vous risquez de perdre définitivement l'accès à votre compte.

---

## 4. Les Passkeys (Clés d'accès)

Les **Passkeys** sont une alternative moderne aux mots de passe traditionnels, déjà disponible sur de nombreux grands services (Google, Apple, Microsoft, GitHub, etc.).

Concrètement, au lieu de taper un mot de passe, vous validez votre connexion directement avec **l'empreinte digitale, la reconnaissance faciale ou le code PIN de votre appareil** :

- Votre appareil conserve une clé cryptographique secrète qui ne quitte jamais votre téléphone ou votre ordinateur.
- Le site web ne reçoit qu'une preuve mathématique que vous êtes bien le propriétaire du compte : même si le site est piraté plus tard, aucun mot de passe ne peut être volé.
- Chaque Passkey est liée techniquement à l'adresse officielle du site, ce qui bloque automatiquement les tentatives de phishing.

---

## 📚 Ressources pour aller plus loin

- **[CNIL — Sécuriser ses mots de passe et comptes en ligne](https://www.cnil.fr/fr/les-conseils-de-la-cnil-pour-un-mot-de-passe-solide)** : recommandations accessibles sur la création et la gestion des mots de passe.
- **[ANSSI — Guide des bonnes pratiques de l'informatique](https://cyber.gouv.fr/publications/guide-des-bonnes-pratiques-de-linformatique)** : références officielles de cybersécurité en France sur l'authentification et la protection des comptes.
- **[OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)** : fiche de référence (en anglais) sur les principes d'authentification.
- **[2FA Directory](https://2fa.directory/)** : annuaire pratique pour vérifier si un site ou service prend en charge la double authentification (et sous quelle forme).

---

## En résumé — Les 3 réflexes à appliquer dès aujourd'hui

1. **Protégez votre boîte mail principale en priorité :** c'est le compte le plus critique, car il permet de réinitialiser les mots de passe de tous vos autres services.
2. **Installez un gestionnaire de mots de passe** pour remplacer progressivement vos mots de passe réutilisés par des mots de passe longs et uniques.
3. **Activez la double authentification** (idéalement via une application dédiée) sur vos comptes importants et mettez vos codes de récupération à l'abri.

---

⬅️ [Retour au sommaire](../README.md) | ➡️ [Chapitre suivant : Sécurisation des appareils et des réseaux](./02-appareils-et-reseaux.md)
