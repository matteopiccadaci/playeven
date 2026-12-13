---
layout: default
title: Politique de confidentialité de PlayEven
lang: fr
---

[Italiano](index.md) · [English](en.md) · [Français](fr.md) · [Español](es.md) · [Português](pt.md) · [Deutsch](de.md)

# Politique de confidentialité de PlayEven

*Dernière mise à jour : 13 décembre 2026*

Cette politique s'applique à l'application **PlayEven** pour iPhone, y compris le Widget d'écran d'accueil et l'Activité en direct sur l'écran verrouillé et la Dynamic Island.

## En bref

- PlayEven ne nécessite aucun compte et n'utilise aucun serveur propre au développeur : vos données restent sur votre appareil et dans iCloud (CloudKit).
- Aucune donnée n'est transmise au développeur : PlayEven ne contient aucune publicité ni aucun outil d'analyse ou de suivi.
- Les groupes partagés reposent sur le partage iCloud d'Apple (CKShare) : seules les personnes disposant du lien d'invitation peuvent accéder au groupe.

## 1. Responsable du traitement

Matteo Piccadaci, e-mail [matteopiccadaci02@gmail.com](mailto:matteopiccadaci02@gmail.com).

Le traitement est conforme au Règlement général sur la protection des données de l'Union européenne (RGPD, Règlement UE 2016/679).

## 2. Données conservées sur votre appareil

- **Groupes et joueurs :** nom du groupe, liste des joueurs, notes techniques et note globale (visibles et modifiables dans l'app uniquement par les administrateurs du groupe), équipes générées, contraintes de paires et préférences locales.
- **Matchs et présences :** historique des matchs, scores, buteurs, buts contre son camp, notes, matchs programmés (date, heure, format et lieu facultatif), réponses de présence (Présent, Peut-être, Absent) et nom affiché des participants.
- **Match en direct et Widget :** le match en cours reste enregistré uniquement sur votre iPhone jusqu'au coup de sifflet final et peut mettre à jour l'Activité en direct locale (`ActivityKit`). Un aperçu du prochain match (nom du groupe, date, lieu, compteurs de présences et votre réponse éventuelle) est partagé localement entre PlayEven et son Widget via l'App Group de l'appareil.
- **Rappels locaux :** si vous activez un rappel pour un match programmé, PlayEven planifie une notification locale sur votre iPhone via iOS, sans passer par aucun serveur.
- **Import depuis une capture d'écran WhatsApp :** si vous importez une capture des votes d'un sondage WhatsApp via le sélecteur photo du système ou le presse-papiers, la reconnaissance de texte (Apple Vision) s'exécute entièrement sur votre iPhone sans accès à votre photothèque ; les captures ne sont ni enregistrées ni envoyées hors de l'appareil et les associations nom-joueur mémorisées restent stockées uniquement en local.
- **Sauvegardes, exports et partages :** les fichiers JSON exportés (effectif et historique) et les images partagées (terrain tactique, carte de résultat) restent entièrement sous votre contrôle et ne sont envoyés qu'aux personnes ou apps que vous choisissez.

## 3. Synchronisation et partage via iCloud (CloudKit)

PlayEven utilise exclusivement l'infrastructure iCloud (CloudKit) d'Apple pour synchroniser et partager les groupes :

- **Base privée du créateur :** lorsque vous créez un groupe, ses données sont stockées dans la base de données privée iCloud de votre compte Apple.
- **Partage par lien (CKShare) :** pour inviter d'autres membres, PlayEven crée un lien de partage iCloud en lecture et écriture. Toute personne ouvrant ce lien rejoint le groupe via la base partagée iCloud d'Apple et peut consulter et mettre à jour joueurs, matchs, présences et son propre nom affiché. Dans l'app, la consultation et la modification des évaluations des joueurs et des réglages du groupe restent réservées au créateur et aux administrateurs désignés.
- **Notifications silencieuses :** Apple CloudKit utilise des notifications silencieuses en arrière-plan uniquement pour informer les appareils qu'un groupe a été mis à jour.
- **Aucun accès du développeur :** les données sont conservées par Apple conformément aux conditions et à la politique de confidentialité d'iCloud. Le développeur de PlayEven ne peut ni accéder à vos groupes ni les lire.

## 4. Données quittant votre appareil

Uniquement les données de groupe synchronisées via iCloud (CloudKit) décrites à la section 3, dans votre compte Apple et partagées exclusivement avec les personnes disposant du lien du groupe. PlayEven n'envoie jamais de données aux serveurs du développeur ni à des tiers.

## 5. Aucune publicité ni suivi

PlayEven n'affiche aucune publicité, n'intègre aucune bibliothèque tierce d'analyse, de télémétrie ou de profilage, et ne vous suit pas entre applications et sites web.

## 6. Contrôle, conservation et suppression

- **Créateur du groupe :** vous pouvez retirer un participant à tout moment (révoquant immédiatement son accès au groupe partagé) ou supprimer le groupe pour tout le monde directement depuis l'app.
- **Participants :** vous pouvez quitter un groupe à tout moment depuis les réglages du groupe, ce qui le supprime immédiatement de votre appareil.
- **Désinstallation et iCloud :** désinstaller PlayEven supprime les données locales de votre appareil ; les groupes stockés dans votre base privée iCloud peuvent aussi être gérés ou supprimés dans les Réglages de l'iPhone, section iCloud.
- **Assistance :** PlayEven ne stockant aucune donnée sur des serveurs propres, pour toute demande relative à vos données écrivez à [matteopiccadaci02@gmail.com](mailto:matteopiccadaci02@gmail.com) : réponse sous 30 jours, sans frais.

## 7. Vos droits (RGPD)

Conformément aux articles 15 à 22 du RGPD, vous disposez d'un droit d'accès, de rectification, d'effacement et de portabilité de vos données : les administrateurs peuvent exporter l'effectif et les matchs au format ouvert JSON, et vos données iCloud restent toujours sous le contrôle de votre compte Apple. Vous pouvez également introduire une réclamation auprès de votre autorité de protection des données (par exemple la CNIL en France ou le Garante en Italie, [www.garanteprivacy.it](https://www.garanteprivacy.it)).

## 8. Modifications

En cas de mise à jour de cette politique, la nouvelle version sera disponible directement dans l'app (Réglages du groupe › Informations › Politique de confidentialité) avec la date de mise à jour.

## Contact

Pour toute question, remarque ou suggestion concernant PlayEven, écrivez à [matteopiccadaci02@gmail.com](mailto:matteopiccadaci02@gmail.com).
