# 01 — Authentification et gestion des accès

## Introduction

L'authentification est le processus qui consiste à vérifier l'identité d'un utilisateur, d'un appareil ou d'un système afin de s'assurer que la personne ou l'entité qui tente d'accéder à une ressource y est bien autorisée *(source : [Malwarebytes](https://www.malwarebytes.com/fr/cybersecurity/basics/what-is-authentication))*.

C'est la **première ligne de défense** des données personnelles. Si une personne mal intentionnée détient votre mot de passe, aucune autre protection ne suffira : les systèmes se comporteront comme si l'attaquant était légitime, puisqu'il possède déjà la clé d'accès à vos données.

L'erreur n°1 de la plupart des utilisateurs est la **réutilisation d'un même mot de passe** sur plusieurs sites internet.

**Pourquoi est-ce dangereux ?**
Prenons un exemple concret : demain, un service ou un site sur lequel vous êtes inscrit subit une fuite de données, exposant ainsi votre adresse e-mail et votre mot de passe. Si vous avez utilisé ce même mot de passe sur un réseau social ou votre boîte mail, un attaquant pourra réutiliser ces identifiants volés pour se connecter à vos autres comptes. C'est ce qu'on appelle un **effet domino**.

---

## 1. Qu'est-ce qu'un mot de passe solide ?

On pourrait penser qu'un mot de passe court avec des caractères complexes est plus sécurisé qu'un mot de passe long, mais en réalité, **c'est avant tout la longueur qui rend un mot de passe difficile à casser**. Un programme automatisé teste des milliards de combinaisons à grande vitesse : plus un mot de passe ou une phrase est long, plus le nombre de combinaisons possibles augmente et plus l'attaque prend du temps.

Il vaut donc mieux privilégier **un mot de passe long et unique pour chaque compte** (par exemple une phrase de plusieurs mots ou une chaîne longue générée aléatoirement) plutôt que de réutiliser un mot de passe court simplement agrémenté de quelques symboles.

---

## 2. Utiliser un gestionnaire de mots de passe

Comme il est difficile de retenir un mot de passe différent et suffisamment long pour chaque service, un **gestionnaire de mots de passe** permet de stocker tous vos identifiants dans un coffre-fort chiffré. Vous n'avez qu'un seul mot de passe principal à retenir (le mot de passe maître) pour déverrouiller l'ensemble, et l'outil génère des mots de passe uniques pour chaque site.

Parmi les solutions reconnues, on peut citer **Bitwarden** (open source, gratuit, synchronisé sur vos appareils) ou **KeePassXC** (qui enregistre vos mots de passe dans un fichier chiffré stocké localement sur votre machine).

---

## 3. Activer la double authentification (2FA)

La double authentification ajoute une seconde étape de vérification en plus du mot de passe. Même si quelqu'un connaît votre mot de passe, il lui faudra un second élément (comme un code temporaire ou une clé physique) pour valider la connexion.

* **SMS ou e-mail :** pratique au quotidien, mais moins sûr qu'une application dédiée ou une clé physique (risque d'interception ou de détournement de ligne).
* **Application d'authentification (TOTP) :** génère des codes temporaires à usage unique (par exemple **Ente Auth**, **2FAS** ou **Aegis**). C'est une très bonne base pour vos comptes importants.
* **Clé de sécurité physique :** offre un niveau de protection encore plus élevé pour les comptes les plus critiques.

Pensez également à conserver vos **codes de récupération** dans un endroit sûr : en cas de perte ou de changement de téléphone, ils vous éviteront de perdre l'accès à vos comptes.

---

## 4. Les Passkeys (Clés d'accès)

Les **Passkeys** permettent de se connecter sans mot de passe traditionnel, en s'appuyant sur la sécurité de l'appareil (empreinte digitale, reconnaissance faciale ou code PIN). Comme la clé reste liée au site officiel et à votre appareil, ce mécanisme protège efficacement contre les faux sites d'hameçonnage (*phishing*).

---

## En résumé

* Ne réutilisez jamais le même mot de passe sur plusieurs services.
* Privilégiez la longueur et l'unicité, avec l'aide d'un gestionnaire de mots de passe.
* Activez la double authentification sur vos comptes sensibles et mettez vos codes de récupération à l'abri.
