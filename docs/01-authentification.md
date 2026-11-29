# 01 — Authentification et gestion des accès

## Introduction

L'authentification est le processus qui consiste à vérifier l'identité d'un utilisateur, d'un appareil ou d'un système afin de s'assurer que la personne ou l'entité qui tente d'accéder à une ressource y est bien autorisée *(source : [Malwarebytes](https://www.malwarebytes.com/fr/cybersecurity/basics/what-is-authentication))*.

C'est la **première ligne de défense** des données personnelles. Si une personne mal intentionnée détient votre mot de passe, aucune autre protection ne suffira : les systèmes se comporteront comme si l'attaquant était légitime, puisqu'il possède déjà la clé d'accès à vos données.

L'erreur n°1 de la plupart des utilisateurs est la **réutilisation d'un même mot de passe** sur plusieurs sites internet.

**Pourquoi est-ce dangereux ?**
Prenons un exemple concret : demain, un site sur lequel vous êtes inscrit (une boutique en ligne, un forum ou une application) subit une fuite de données, exposant ainsi votre adresse e-mail et votre mot de passe. Si vous avez utilisé ce même mot de passe sur un réseau social ou votre boîte mail, un attaquant pourra réutiliser ces identifiants volés pour se connecter automatiquement à vos autres comptes. C'est ce qu'on appelle un **effet domino** (ou *credential stuffing*).

```mermaid
flowchart LR
    A["Fuite de données sur un site secondaire<br/>(email + mot de passe exposés)"] --> B["Test automatique sur d'autres services<br/>(credential stuffing)"]
    B --> C{"Mot de passe réutilisé ?"}
    C -- "Oui" --> D["Prise de contrôle des autres comptes<br/>(boîte mail, réseaux sociaux, etc.)"]
    C -- "Non" --> E["Les autres comptes restent protégés"]
```

---

## 1. Qu'est-ce qu'un mot de passe solide ?

On pourrait penser qu'un mot de passe court avec des caractères complexes est plus sécurisé qu'un mot de passe long, mais en réalité, **c'est avant tout la longueur qui rend un mot de passe difficile à casser**.

### Pourquoi la longueur bat la complexité pure ?
Pour craquer un mot de passe, un programme automatisé (attaque par force brute ou par dictionnaire) teste des milliards de combinaisons par seconde :
* Un mot de passe court de 8 caractères, même avec des symboles comme `S0leil!2`, ne possède pas assez de combinaisons possibles et peut être retrouvé rapidement.
* À l'inverse, chaque caractère ajouté multiplie de façon exponentielle le nombre de possibilités. Une suite de 16 à 20 caractères demanderait des siècles de calcul pour être testée intégralement.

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
    M["Mot de passe maître<br/>(retenu par l'utilisateur)"] --> C["Coffre-fort chiffré<br/>(Bitwarden / KeePassXC)"]
    C --> S1["Compte 1 — mot de passe unique de 20 car."]
    C --> S2["Compte 2 — mot de passe unique de 20 car."]
    C --> S3["Compte 3 — mot de passe unique de 20 car."]
```

### Quel outil choisir ?
* **[Bitwarden](https://bitwarden.com/)** : open source, gratuit, simple à prendre en main et synchronisé entre votre ordinateur (extension navigateur) et votre téléphone ([centre d'aide Bitwarden](https://bitwarden.com/help/)).
* **[KeePassXC](https://keepassxc.org/)** : open source et 100 % hors-ligne. Vos mots de passe sont stockés dans un fichier chiffré localement sur votre ordinateur ou votre clé USB, sans jamais passer par internet ([documentation KeePassXC](https://keepassxc.org/docs/)).

---

## 3. Activer la double authentification (2FA)

La double authentification (ou authentification à deux facteurs) ajoute une **seconde vérification** après la saisie du mot de passe. Même si quelqu'un vole votre mot de passe, il restera bloqué devant cette deuxième barrière.

Toutes les méthodes de 2FA n'offrent pas le même niveau de sécurité :

* **Par SMS ou par e-mail (niveau de base) :** pratique, mais vulnérable au détournement de carte SIM (*SIM swapping*) ou au piratage de la boîte mail.
* **Par application d'authentification — TOTP (recommandé) :** une application sur votre smartphone génère un code à 6 chiffres qui change toutes les 30 secondes, même sans réseau. Exemples : **[Ente Auth](https://ente.io/auth/)**, **[2FAS](https://2fas.com/)** ou **[Aegis Authenticator](https://getaegis.app/)**.
* **Par clé de sécurité physique — FIDO2 (niveau maximal) :** un petit boîtier USB ou NFC (comme une **[YubiKey](https://www.yubico.com/)**) à brancher ou approcher du téléphone pour valider la connexion.

> **Attention aux codes de récupération :** sauvegardez toujours les codes de secours affichés lors de l'activation de la 2FA (sur papier ou en lieu sûr) pour ne pas perdre l'accès à vos comptes si vous perdez votre téléphone.

---

## 4. Les Passkeys (Clés d'accès)

Les **Passkeys** remplacent le mot de passe traditionnel par la validation biométrique (empreinte, visage) ou le code PIN de votre appareil :
* La clé cryptographique secrète ne quitte jamais votre appareil.
* Liée techniquement à l'adresse officielle du site, une Passkey bloque automatiquement les tentatives de phishing.

---

## 📚 Ressources pour aller plus loin

* **[CNIL — Sécuriser ses mots de passe et comptes en ligne](https://www.cnil.fr/fr/les-conseils-de-la-cnil-pour-un-mot-de-passe-solide)**
* **[ANSSI — Guide des bonnes pratiques de l'informatique](https://cyber.gouv.fr/publications/guide-des-bonnes-pratiques-de-linformatique)**
* **[2FA Directory](https://2fa.directory/)**

---

## En résumé — Les 3 réflexes à appliquer dès aujourd'hui

1. **Protégez votre boîte mail principale en priorité** (elle permet de réinitialiser tous vos autres comptes).
2. **Installez un gestionnaire de mots de passe** pour utiliser un mot de passe long et unique par service.
3. **Activez la double authentification** et sauvegardez vos codes de récupération.

---

⬅️ [Retour au sommaire](../README.md) | ➡️ [Chapitre suivant : Sécurisation des appareils et des réseaux](./02-appareils-et-reseaux.md)
