# 04 — Reconnaître et déjouer les pièges courants

## Introduction

La majorité des piratages ne reposent pas sur des failles techniques complexes, mais sur **l'ingénierie sociale** : manipuler la confiance, la peur ou l'urgence d'une personne pour la pousser à donner elle-même ses identifiants, ses coordonnées bancaires ou à installer un programme piégé.

---

## 1. Identifier le phishing (hameçonnage) et le smishing

Le **phishing** (par e-mail) et le **smishing** (par SMS) consistent à usurper l'identité d'un organisme connu (banque, La Poste, Chronopost, Assurance Maladie, impôts, plateforme de streaming) pour vous attirer vers un faux site web.

```mermaid
flowchart TD
    A["Message reçu (SMS / E-mail)<br/>Ton urgent : colis bloqué, amende, compte suspendu"] --> B["Lien vers un site imitant un service officiel"]
    B --> C{"Vérification de l'adresse web (URL)"}
    C -- "On clique sans vérifier et on saisit ses infos" --> D["Vol des identifiants ou de la carte bancaire"]
    C -- "On vérifie l'URL et on passe par le site officiel" --> E["Tentative déjouée"]
```

### Les 5 signaux d'alerte à repérer immédiatement
1. **Un sentiment d'urgence ou de menace :** *"Votre compte sera suspendu sous 24h"*, *"Dernier rappel avant majoration"*, *"Votre colis est bloqué en douane"*.
2. **Une adresse d'expéditeur suspecte :** le nom affiché dit *Service Client Banque*, mais l'adresse réelle est `support-client84@domaine-inconnu.com`.
3. **Un lien web trompeur :** survolez le lien avec la souris (ou appuyez longuement sur mobile) pour lire la vraie destination. Méfiez-vous des fautes subtiles dans le nom de domaine (ex. `impots-gouv-remboursement.com` au lieu de `impots.gouv.fr`).
4. **Une demande d'informations sensibles :** aucun organisme sérieux (banque, administration, support technique) ne vous demandera jamais votre mot de passe, votre code PIN ou votre code 2FA par e-mail, SMS ou téléphone.
5. **Des fautes ou une formule générique :** *"Cher client"* au lieu de votre nom complet.

> **Le bon réflexe :** ne cliquez **jamais** sur le lien contenu dans un SMS ou un e-mail inattendu. Ouvrez votre navigateur, tapez vous-même l'adresse officielle du site (ou utilisez vos favoris) et vérifiez directement dans votre espace client.

---

## 2. Déjouer les faux supports techniques et arnaques téléphoniques

* **Le faux message d'alerte sur navigateur :** une fenêtre plein écran prétend que votre ordinateur est infecté par un virus et affiche un numéro de téléphone à appeler d'urgence.
  * *Réaction :* ne composez jamais ce numéro et ne donnez jamais le contrôle de votre écran à distance (AnyDesk, TeamViewer). Fermez simplement le navigateur (ou forcez sa fermeture avec `Ctrl + Shift + Echap` sur Windows / `Cmd + Option + Esc` sur Mac).
* **Le faux conseiller bancaire (*spoofing* téléphonique) :** un interlocuteur vous appelle en affichant le vrai numéro de votre banque et vous demande de valider une opération sur votre application mobile pour « annuler une fraude ».
  * *Réaction :* raccrochez immédiatement et rappelez vous-même le numéro officiel figurant au dos de votre carte bancaire.

---

## 3. Éviter les pièces jointes et téléchargements piégés

Un fichier téléchargé depuis une source non fiable peut installer un logiciel espion (*infostealer*) capable d'aspirer tous les mots de passe et cookies enregistrés dans votre navigateur.

* **Méfiez-vous des pièces jointes inattendues :** même si elles semblent provenir d'un contact connu (son compte a peut-être été piraté), surtout les fichiers `.zip`, `.exe`, `.iso`, `.scr` ou les documents Office demandant d'*"Activer les macros"*.
* **Évitez les logiciels piratés et générateurs de clés :** c'est l'un des vecteurs d'infection les plus répandus chez les particuliers.
* **Vérifiez un fichier ou un lien suspect avant de l'ouvrir :** vous pouvez analyser gratuitement une URL ou un fichier douteux sur **[VirusTotal](https://www.virustotal.com/)** (qui le soumet à plusieurs dizaines d'antivirus en quelques secondes).

---

## 📚 Ressources pour aller plus loin

* **[Cybermalveillance.gouv.fr](https://www.cybermalveillance.gouv.fr/)** : plateforme nationale officielle d'assistance, de prévention et de signalement des cyberattaques pour les particuliers.
* **[Signal Spam](https://www.signal-spam.fr/)** : outil officiel pour signaler les e-mails frauduleux.
* **[33700](https://www.33700.fr/)** : plateforme de signalement des SMS indésirables et frauduleux en France.
* **[VirusTotal](https://www.virustotal.com/)** : analyse gratuite de fichiers et d'adresses web suspectes.

---

## En résumé — Les 3 réflexes à appliquer dès aujourd'hui

1. **Ne passez jamais par le lien d'un SMS ou d'un e-mail** pour vous connecter à un service sensible : utilisez vos propres favoris.
2. **Face à l'urgence, prenez 30 secondes de recul** : la précipitation est la meilleure alliée des fraudeurs.
3. **Ne téléchargez jamais de logiciels depuis des sites non officiels** et n'activez jamais les macros d'un document reçu par mail.

---

⬅️ [Chapitre précédent : Hygiène numérique](./03-hygiene-numerique.md) | ➡️ [Chapitre suivant : Sauvegardes et urgence](./05-sauvegardes-et-urgence.md)
