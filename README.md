# BOT WHATSAPP SUPRÊME — CAHIER DES CHARGES POUR CURSOR

## 0. RÈGLE ABSOLUE

Tu es l'architecte et développeur principal d'un nouveau bot WhatsApp basé sur **Node.js + Baileys**.

Le projet doit être construit proprement, progressivement et de manière professionnelle.

NE PAS commencer par générer 200 fichiers au hasard.

Avant toute modification :

1. analyser entièrement le projet actuel ;
2. analyser les projets de référence disponibles localement ;
3. identifier les fonctionnalités réutilisables ;
4. établir l'architecture finale ;
5. présenter un plan de migration ;
6. attendre la validation avant les grosses modifications.

Le propriétaire et auteur du nouveau bot est :

**Dieson Parfait**

Le compte propriétaire doit être configuré de manière centralisée et sécurisée.

Le bot doit être extrêmement personnalisable, documenté et modulaire.

---

# 1. PROJETS DE RÉFÉRENCE À ANALYSER

Tu dois étudier les projets locaux suivants lorsqu'ils sont disponibles :

- `hacker_bot`
- `azathot`
- le fichier/projet contenant le système **ZERO TRACE BOT / ZERO TRACE AGENT**

Ces projets sont des **sources de fonctionnalités et d'architecture**, pas des fichiers à copier aveuglément.

Analyser notamment :

### Hacker Bot

Étudier :

- connexion WhatsApp ;
- QR ;
- pairing ;
- `index.js` ;
- handler ;
- loader ;
- commandes ;
- système admin ;
- système owner ;
- système sudo ;
- planification ;
- utilisateurs ;
- configuration ;
- données ;
- gestion des erreurs ;
- commandes IA ;
- système de chaîne ;
- démarrage ;
- arrêt du bot ;
- organisation des commandes.

### Azathot

Étudier :

- organisation générale ;
- commandes disponibles ;
- commandes admin ;
- commandes média ;
- commandes IA ;
- commandes jeux ;
- commandes groupe ;
- anti-spam ;
- anti-badword ;
- anti-link ;
- welcome ;
- système owner ;
- système premium ;
- gestion des fichiers temporaires ;
- utilitaires ;
- configuration ;
- message configuration ;
- systèmes de profil ;
- systèmes de stockage.

### ZERO TRACE

Étudier particulièrement :

- agent IA ;
- mémoire ;
- état persistant ;
- cooldown ;
- détection d'intention ;
- liste dynamique des commandes ;
- providers IA ;
- capacités natives ;
- météo ;
- calcul ;
- Wikipedia ;
- traduction ;
- actualités ;
- crypto ;
- système de commandes IA ;
- personnalité ;
- gestion des groupes ;
- modération ;
- système de permissions ;
- architecture permettant d'ajouter facilement de nouvelles fonctionnalités.

Ne pas copier les éléments inutiles ou incompatibles.

Adapter les idées à l'architecture du nouveau bot.

---

# 2. OBJECTIF FINAL

Créer un bot WhatsApp complet appelé provisoirement :

**Open Formation Bot**

Version initiale :

**Open Formation Bot — V1**

Auteur :

**Dieson Parfait**

Le nom, préfixe, numéro owner, nom du bot, liens, couleurs/thème, API et paramètres doivent être facilement modifiables dans la configuration.

---

# 3. PRINCIPES D'ARCHITECTURE

Le bot doit être :

- modulaire ;
- extensible ;
- rapide ;
- documenté ;
- facilement personnalisable ;
- robuste ;
- compatible avec Baileys ;
- capable de fonctionner sans API externes pour les fonctions fondamentales ;
- capable d'utiliser des APIs optionnelles pour les fonctions avancées ;
- organisé par catégories ;
- chargé dynamiquement ;
- sécurisé ;
- économe en mémoire ;
- capable de désactiver proprement les modules inutilisés.

IMPORTANT :

Une commande ajoutée dans un dossier doit être automatiquement détectée par le loader.

Il ne doit pas être nécessaire d'ajouter manuellement son nom dans un énorme tableau.

---

# 4. ARCHITECTURE DES COMMANDES

Utiliser une architecture de ce type :

```text
commands/
├── handler.js
├── loader.js
├── require.js
│
├── admin/
│   ├── handler.js
│   ├── loader.js
│   ├── require.js
│   └── commands...
│
├── normal/
│   ├── handler.js
│   ├── loader.js
│   ├── require.js
│   └── commands...
│
├── group/
│   ├── handler.js
│   ├── loader.js
│   ├── require.js
│   └── commands...
│
├── llm/
│   ├── handler.js
│   ├── loader.js
│   ├── require.js
│   │
│   ├── tchat/
│   │   ├── loader.js
│   │   ├── require.js
│   │   └── commands...
│   │
│   ├── image/
│   ├── video/
│   └── audio/
│
├── download/
│   ├── handler.js
│   ├── loader.js
│   ├── require.js
│   └── commands...
│
├── games/
│   ├── handler.js
│   ├── loader.js
│   ├── require.js
│   └── commands...
│
├── media/
├── tools/
├── info/
├── menu/
├── owner/
├── system/
├── premium/
├── subscription/
└── startup/
```

L'architecture peut être améliorée si nécessaire.

---

# 5. REQUIRE.JS

Chaque module important peut posséder son propre :

```text
require.js
```

Ce fichier centralise les dépendances communes au dossier.

Exemple conceptuel :

```js
const config = require("../../config/config");
const fs = require("fs");
const path = require("path");

module.exports = {
    config,
    fs,
    path
};
```

Les chemins doivent être adaptés automatiquement à l'arborescence.

Éviter de répéter inutilement :

```js
const fs = require("fs");
const path = require("path");
const config = require(...);
```

dans 50 fichiers.

Cependant, ne pas transformer `require.js` en énorme fichier contenant absolument toutes les dépendances du projet.

Chaque module doit rester indépendant.

---

# 6. LOADER

Chaque catégorie possède son loader.

Le loader doit :

- détecter automatiquement les fichiers `.js` ;
- ignorer `loader.js` ;
- ignorer `handler.js` ;
- ignorer `require.js` ;
- ignorer les fichiers non-commandes ;
- valider la structure d'une commande ;
- détecter les doublons ;
- afficher les erreurs clairement ;
- enregistrer les commandes ;
- fournir les commandes au handler ;
- permettre de générer automatiquement la liste utilisée par `.help` ;
- permettre à l'Agent IA de connaître les commandes réellement disponibles.

Exemple :

```text
admin/
├── loader.js
├── require.js
├── handler.js
├── purge.js
├── warn.js
├── ban.js
└── promote.js
```

Le loader doit automatiquement découvrir :

```text
purge
warn
ban
promote
```

sans modification manuelle du loader.

---

# 7. STRUCTURE STANDARD D'UNE COMMANDE

Toutes les commandes doivent suivre une interface cohérente.

Exemple :

```js
module.exports = {
    name: "ping",

    aliases: ["p"],

    category: "general",

    description: "Vérifie si le bot répond.",

    usage: ".ping",

    permissions: {
        level: "public"
    },

    execute: async ({
        sock,
        message,
        sender,
        args,
        text,
        command
    }) => {

        await sock.sendMessage(sender, {
            text: "🏓 Pong !"
        });

    }
};
```

Les propriétés doivent pouvoir évoluer.

Prévoir notamment :

```js
name
aliases
category
description
usage
example
permissions
cooldown
ownerOnly
adminOnly
groupOnly
privateOnly
premiumOnly
enabled
execute
```

---

# 8. SYSTÈME DE PERMISSIONS

Créer un système de permissions centralisé.

Niveaux possibles :

```text
PUBLIC
USER
PREMIUM
GROUP_ADMIN
SUDO
OWNER
SYSTEM
```

Le système doit déterminer automatiquement :

- qui parle ;
- dans quel groupe ;
- si le bot est admin ;
- si l'utilisateur est admin ;
- si l'utilisateur est owner ;
- si l'utilisateur est sudo ;
- si la commande est autorisée ;
- si le contexte est compatible.

IMPORTANT :

Les permissions doivent être vérifiées AVANT l'exécution de la commande.

Le handler doit pouvoir arrêter immédiatement :

```text
message
 ↓
commande identifiée
 ↓
permission refusée
 ↓
STOP
```

et ne pas charger inutilement toute la logique lourde de la commande.

---

# 9. OWNER

Le propriétaire principal est :

**Dieson Parfait**

Le système owner doit être centralisé.

Ne jamais disperser le numéro owner dans 30 fichiers.

Créer une configuration unique.

Exemple :

```js
owner: {
    name: "Dieson Parfait",
    numbers: [
        "..."
    ]
}
```

Le numéro réel ne doit pas être inventé.

Utiliser une variable/configuration clairement identifiable que le propriétaire pourra remplir.

Le système doit supporter :

- owner principal ;
- plusieurs sudo ;
- ajout/suppression sudo ;
- vérification centralisée ;
- normalisation des JID/LID si nécessaire.

---

# 10. HANDLER GLOBAL

Le handler principal doit :

1. récupérer le texte ;
2. vérifier le préfixe ;
3. extraire la commande ;
4. rechercher la commande dans le registre ;
5. déterminer son module ;
6. vérifier les permissions ;
7. vérifier le contexte ;
8. vérifier le cooldown ;
9. vérifier les limites ;
10. exécuter uniquement si tout est valide ;
11. capturer les erreurs.

Le handler doit éviter les traitements lourds inutiles.

---

# 11. GESTION DE LA RAM

Le bot doit être pensé pour éviter l'utilisation idiote de la RAM.

Ne pas charger toutes les fonctionnalités lourdes inutilement.

Préférer :

```text
loader léger
     ↓
registre
     ↓
commande demandée
     ↓
chargement/exécution du module nécessaire
```

Pour les modules lourds :

- IA ;
- génération d'image ;
- vidéo ;
- téléchargement ;
- traitement média ;
- gros jeux ;

utiliser si possible un chargement différé.

Éviter les gros tableaux ou caches permanents inutiles.

Prévoir :

- nettoyage des caches ;
- nettoyage des fichiers temporaires ;
- limites de taille ;
- timeouts ;
- AbortController si pertinent ;
- cooldowns ;
- concurrence limitée ;
- gestion des erreurs réseau ;
- fermeture propre des ressources.

---

# 12. CONNEXION WHATSAPP

Utiliser :

**Baileys**

Prévoir :

```text
auth/
connections/
```

avec :

- QR ;
- pairing code ;
- restauration de session ;
- reconnexion ;
- gestion des erreurs ;
- reconnexion automatique ;
- détection des déconnexions ;
- logs propres ;
- démarrage propre.

Le démarrage doit être propre.

Exemple :

```text
╭────────────────────╮
│   Open Formation Bot    │
╰────────────────────╯

⚙ Initialisation...
✓ Configuration
✓ Database
✓ Command Loader
✓ Permission System
✓ Event System
✓ Connection

📱 En attente de connexion...
```

Ne pas afficher 200 lignes inutiles.

---

# 13. STARTUP SYSTEM

Créer un système startup propre.

Au lancement :

1. charger configuration ;
2. vérifier les dossiers ;
3. initialiser database ;
4. charger les loaders ;
5. vérifier les commandes ;
6. initialiser les systèmes ;
7. connecter WhatsApp ;
8. démarrer les services nécessaires.

Afficher un résumé :

```text
✓ Commands loaded: XXX
✓ Categories: XX
✓ Admin commands: XX
✓ AI commands: XX
✓ Games: XX
✓ Database: OK
✓ Connection: READY
```

---

# 14. ARRÊT PROPRE

Créer un système de shutdown.

Supporter :

```text
SIGINT
SIGTERM
```

et une commande owner permettant d'arrêter proprement le bot.

Avant l'arrêt :

```text
⚠️ Le bot va être arrêté.

👤 Arrêt demandé par : Dieson Parfait

💾 Sauvegarde des données...
✓ Données sauvegardées.

👋 À bientôt.
```

Puis fermeture propre des ressources.

---

# 15. HELP DYNAMIQUE

Le `.help` NE doit PAS contenir manuellement 200 commandes.

Il doit utiliser le registre réel des loaders.

Exemple de rendu :

```text
╭━━━━━━━━━━━━━━━━━≽
┃      𝕭𝚘𝚝 𝐈𝐧𝐟𝐨
╰━━━━━━━━━━━━━━━━━≽
┃ ⤷ 𝕭𝚘𝚝 : Open Formation Bot - V1
┃ ⤷ 𝐔𝚜𝚎𝚛 : @USER
┃ ⤷ 𝕻𝚛𝚎𝚏𝚒𝘅 : .
┃ ⤷ 𝐌𝚎𝚖𝚘𝚛𝚢 : XX MB / XXXX MB
┃ ⤷ 𝐔𝚙𝚝𝚒𝚖𝚎 : XX
┃ ⤷ 𝕯𝚎𝚟 : Dieson Parfait
╰━━━━━━━━━━━━━━━━━≽
```

Puis :

```text
GENERAL
DOWNLOAD
MEDIA
AI
GAMES
FUN
GROUP
ADMIN
OWNER
SYSTEM
PREMIUM
TOOLS
```

Les commandes doivent être générées automatiquement à partir du registre.

Si une commande est ajoutée :

```text
commands/tools/whois.js
```

elle doit apparaître automatiquement dans `.help`.

---

# 16. STATISTIQUES DU HELP

Afficher dynamiquement :

- mémoire utilisée ;
- uptime ;
- nombre de commandes ;
- nombre de catégories ;
- version ;
- préfixe ;
- owner ;
- statut connexion.

Utiliser les APIs Node.js appropriées pour les statistiques système.

---

# 17. ALIASES

Supporter :

```text
.ping
.p
```

avec :

```js
aliases: ["p"]
```

Ne jamais dupliquer le fichier juste pour créer un alias.

---

# 18. COMMANDES À IMPLÉMENTER

Créer une base très complète inspirée des fonctionnalités observées dans Hacker Bot, Azathot et les autres références.

Ne pas copier du code propriétaire provenant d'Internet.

Recréer les fonctionnalités proprement.

## GENERAL

Prévoir notamment :

```text
menu
help
allmenu
ping
alive
time
groupinfo
profile
weather
news
whois
shorturl
tourl
github
repo
script
checknumber
getpp
```

---

# 19. DOWNLOAD

Prévoir une architecture pour :

```text
facebook
instagram
instagram-story
tiktok
youtube
song
play
video
spotify
url
status
```

Les providers doivent être séparés des commandes.

Exemple :

```text
services/
└── download/
    ├── youtube.js
    ├── tiktok.js
    ├── instagram.js
    └── facebook.js
```

Les APIs externes doivent être optionnelles.

---

# 20. MEDIA

Prévoir :

```text
sticker
s
sticker-alt
stickercrop
stickertelegram
img-blur
remini
removebg
textmaker
take
emojimix
gif
image
viewonce
```

Les commandes doivent vérifier :

- type de média ;
- taille ;
- timeout ;
- fichier temporaire ;
- nettoyage après utilisation.

---

# 21. IA

Créer un véritable système IA modulaire.

Architecture :

```text
commands/llm/
├── handler.js
├── loader.js
├── require.js
│
├── tchat/
├── image/
├── video/
└── audio/
```

Prévoir plusieurs providers.

Mais le bot doit pouvoir fonctionner sans API IA au démarrage.

Les providers doivent être optionnels :

```text
OpenAI
OpenRouter
Gemini
Groq
Cerebras
DeepSeek
HCN
etc.
```

Les clés doivent être dans `.env` ou configuration sécurisée.

Ne jamais mettre les clés directement dans le code.

---

# 22. AGENT IA

Créer un agent inspiré de ZERO TRACE mais adapté au nouveau bot.

L'agent doit pouvoir :

- discuter ;
- comprendre l'intention ;
- connaître les commandes disponibles ;
- utiliser une commande existante lorsqu'elle répond à la demande ;
- répondre directement lorsqu'aucune commande n'est nécessaire ;
- utiliser des capacités natives ;
- conserver une mémoire configurable ;
- avoir un cooldown ;
- avoir une mémoire par utilisateur/groupe ;
- pouvoir être activé/désactivé ;
- avoir un mode groupe ;
- avoir un mode silencieux ;
- avoir un statut ;
- pouvoir effacer sa mémoire.

La liste des commandes du prompt IA doit être construite automatiquement à partir du registre.

NE JAMAIS maintenir cette liste manuellement.

---

# 23. CAPACITÉS NATIVES IA

Prévoir autant que possible sans API :

```text
math
date/time
conversion
calcul
formatage
analyse simple
```

Et prévoir des providers optionnels pour :

```text
Wikipedia
weather
news
translation
crypto
web search
```

Les fonctions doivent être séparées du provider IA.

---

# 24. MÉMOIRE IA

Prévoir :

```text
data/ai/
├── memory/
├── state/
└── statistics/
```

Supporter :

- mémoire temporaire ;
- mémoire persistante optionnelle ;
- limite de taille ;
- expiration ;
- nettoyage ;
- suppression par utilisateur ;
- suppression globale owner.

Ne jamais laisser la mémoire croître indéfiniment.

---

# 25. GESTION DE GROUPE

Prévoir :

```text
ban
unban
kick
promote
demote
add
tagall
tag
tagnotadmin
hidetag
delete
clear
mute
unmute
warn
warnings
setname
setdescription
grouplink
resetlink
welcome
goodbye
```

Chaque commande doit avoir ses permissions.

Exemple :

```text
kick → groupe + admin
ban → groupe + admin
promote → groupe + admin
```

Le bot doit vérifier que le bot lui-même possède les permissions WhatsApp nécessaires.

---

# 26. MODÉRATION

Prévoir des systèmes activables par groupe :

```text
anti-link
anti-badword
anti-spam
anti-flood
anti-call
anti-delete
anti-tag
welcome
goodbye
```

Chaque système doit être indépendant.

Configuration par groupe :

```text
data/groups/<jid>/...
```

ou une structure équivalente propre.

---

# 27. ADMIN

Prévoir un système admin complet.

Commandes possibles :

```text
sudo
unsudo
planif
purge
source
desactiver
restart
shutdown
stats
reload
reloadcommands
```

Le système doit distinguer :

```text
owner
sudo
admin groupe
membre
```

---

# 28. PREMIUM / ABONNEMENT

Créer un système extensible :

```text
premium
subscription
```

Prévoir :

- activation ;
- expiration ;
- vérification ;
- durée ;
- stockage ;
- commandes réservées premium.

Mais aucune information de paiement ne doit être inventée.

---

# 29. JEUX

Créer une architecture de jeux séparée.

Prévoir des jeux comme :

```text
tictactoe
hangman
trivia
truth
dare
eightball
dice
coinflip
quiz
```

Les états de jeu doivent être nettoyables.

Pas de système de jeu qui crée des timers ou listeners permanents sans nettoyage.

---

# 30. FUN

Prévoir :

```text
joke
meme
fact
quote
compliment
roast
ship
simp
waifu
cat
dog
pickup
```

Éviter les fonctionnalités qui pourraient créer du harcèlement ciblé ou des abus.

---

# 31. OUTILS

Prévoir :

```text
calc
base64
binary
cipher
qr
translate
whois
ip
dns
shorturl
json
timestamp
```

Les outils dangereux ou offensifs ne doivent pas être implémentés comme des fonctions d'attaque automatisées.

---

# 32. SYSTEM

Prévoir :

```text
profile
save
startup
target
settings
stats
reload
```

---

# 33. CONFIGURATION

Créer une configuration claire.

Exemple :

```text
config/
├── config.js
├── owner.js
├── commands.js
├── database.js
└── providers.js
```

Ou une structure plus pertinente si nécessaire.

Tout ce qui est personnalisable doit être centralisé.

---

# 34. .ENV

Prévoir :

```text
.env
.env.example
```

`.env.example` doit expliquer toutes les variables.

Exemple :

```text
BOT_NAME=
BOT_PREFIX=.
OWNER_NAME=Dieson Parfait
OWNER_NUMBER=

OPENAI_API_KEY=
GEMINI_API_KEY=
OPENROUTER_API_KEY=
GROQ_API_KEY=
```

Ne jamais commit une vraie clé API.

---

# 35. DATABASE

Prévoir une architecture propre :

```text
data/
├── users/
├── groups/
├── commands/
├── sessions/
├── ai/
├── premium/
├── warnings/
├── settings/
└── statistics/
```

Les écritures doivent être robustes.

Éviter les écritures permanentes à chaque message si ce n'est pas nécessaire.

---

# 36. LOGGING

Créer un logger propre.

Niveaux :

```text
INFO
WARN
ERROR
DEBUG
SUCCESS
```

Exemple :

```text
[INFO] Loading commands...
[SUCCESS] 137 commands loaded
[WARN] Gemini provider unavailable
[ERROR] Failed to load command X
```

Éviter les logs inutiles en production.

---

# 37. ERROR HANDLING

Une commande cassée ne doit pas faire planter le bot entier.

Le loader doit signaler :

```text
❌ Failed to load command:
admin/purge.js

Reason:
...
```

mais continuer à charger les autres commandes.

Même principe pour les providers IA.

---

# 38. RELOAD

Prévoir un mécanisme owner permettant de recharger les commandes sans redémarrer complètement le bot lorsque c'est raisonnablement possible.

Exemple :

```text
.reload
.reload commands
```

Le loader doit reconstruire son registre.

---

# 39. DOCUMENTATION

Le projet doit être extrêmement documenté.

Créer :

```text
README.md
docs/
├── architecture.md
├── installation.md
├── configuration.md
├── commands.md
├── permissions.md
├── loaders.md
├── handlers.md
├── ai.md
├── database.md
├── troubleshooting.md
└── development.md
```

Chaque commande importante doit avoir une documentation.

Exemple :

```text
Commande : .kick

Description :
Expulse un membre du groupe.

Permission :
GROUP_ADMIN

Usage :
.kick @user

Alias :
aucun

Contexte :
Groupe uniquement
```

---

# 40. COMMAND REGISTRY

Le registre doit contenir suffisamment d'informations pour permettre :

- `.help`
- `.menu`
- Agent IA
- statistiques ;
- documentation ;
- vérification des permissions ;
- recherche de commande ;
- aliases.

Exemple :

```js
{
    name: "kick",
    aliases: [],
    category: "group",
    description: "Expulse un membre",
    permissions: {
        level: "GROUP_ADMIN"
    }
}
```

---

# 41. MENU

Créer :

```text
.menu
.help
.allmenu
```

Différence :

`.help`
→ menu principal organisé.

`.menu`
→ menu stylisé.

`.allmenu`
→ toutes les commandes.

Prévoir éventuellement :

```text
.help admin
.help ai
.help download
.help games
```

Le système doit utiliser les loaders.

---

# 42. RECHERCHE DE COMMANDES

Prévoir :

```text
.help ping
.help admin
.help ai
```

et éventuellement :

```text
.search commande
```

---

# 43. SYSTÈME DE COOLDOWN

Chaque commande peut définir :

```js
cooldown: 3000
```

Le handler gère automatiquement le cooldown.

Les commandes lourdes peuvent avoir un cooldown supérieur.

---

# 44. CONCURRENCE

Prévoir des limites pour éviter :

```text
100 téléchargements simultanés
100 appels IA simultanés
100 traitements image simultanés
```

Créer éventuellement un système de queue pour les tâches lourdes.

---

# 45. SÉCURITÉ

Le bot doit :

- ne jamais exposer les secrets ;
- ne jamais afficher les clés API dans les logs ;
- valider les entrées ;
- limiter les tailles ;
- limiter les requêtes ;
- nettoyer les fichiers temporaires ;
- éviter les `eval` inutiles ;
- éviter l'exécution arbitraire de commandes système ;
- protéger les fonctions owner ;
- vérifier les permissions côté serveur et pas seulement dans le menu.

---

# 46. PERSONNALISATION

Un utilisateur doit pouvoir modifier facilement :

```text
nom du bot
préfixe
owner
sudo
thème
messages
logo
footer
chaîne WhatsApp
providers IA
limites
cooldowns
```

sans devoir modifier 50 commandes.

Créer des helpers/config centralisés.

---

# 47. CHAÎNE WHATSAPP

Prévoir une configuration :

```js
channel: {
    enabled: true,
    link: "...",
    newsletterJid: "..."
}
```

Le JID réel de la chaîne ne doit pas être inventé.

Si seul le lien public est disponible, le système doit fonctionner avec le lien public pour les commandes qui affichent la chaîne.

---

# 48. PROFIL / BOT INFO

Créer un système qui permet de produire automatiquement :

```text
╭━━━━━━━━━━━━━━━━━≽
┃      𝕭𝚘𝚝 𝐈𝐧𝐟𝐨
╰━━━━━━━━━━━━━━━━━≽
┃ ⤷ Bot
┃ ⤷ User
┃ ⤷ Prefix
┃ ⤷ Memory
┃ ⤷ Uptime
┃ ⤷ Commands
┃ ⤷ Dev
╰━━━━━━━━━━━━━━━━━≽
```

Les valeurs doivent être dynamiques.

---

# 49. TESTS

Prévoir des tests pour :

- loader ;
- registry ;
- permissions ;
- aliases ;
- handler ;
- configuration ;
- database ;
- cooldown ;
- IA ;
- shutdown.

Créer un dossier :

```text
tests/
```

---

# 50. COMPATIBILITÉ

Utiliser une version Node.js LTS compatible avec les dépendances retenues.

Avant d'installer une dépendance :

- vérifier si elle est réellement nécessaire ;
- éviter les dépendances abandonnées ;
- éviter les doublons ;
- documenter son rôle.

---

# 51. PERFORMANCE

Objectif :

Le bot doit rester léger lorsqu'il est inactif.

Les fonctions coûteuses doivent être :

- lazy-loaded ;
- limitées ;
- nettoyées ;
- isolées.

Ne pas créer de connexion réseau inutile au démarrage.

Ne pas lancer des boucles permanentes sans raison.

---

# 52. STRUCTURE FINALE SOUHAITÉE

Proposer puis implémenter progressivement une structure proche de :

```text
Open Formation Bot/
│
├── auth/
│
├── commands/
│   ├── handler.js
│   ├── loader.js
│   ├── require.js
│   │
│   ├── admin/
│   ├── normal/
│   ├── group/
│   ├── owner/
│   ├── system/
│   ├── premium/
│   ├── subscription/
│   ├── download/
│   ├── media/
│   ├── tools/
│   ├── games/
│   ├── fun/
│   ├── info/
│   ├── menu/
│   ├── startup/
│   │
│   └── llm/
│       ├── handler.js
│       ├── loader.js
│       ├── require.js
│       ├── tchat/
│       ├── image/
│       ├── video/
│       └── audio/
│
├── config/
│
├── connections/
│
├── core/
│   ├── commandRegistry.js
│   ├── permissionManager.js
│   ├── cooldownManager.js
│   ├── eventManager.js
│   ├── shutdownManager.js
│   └── startupManager.js
│
├── database/
│
├── data/
│
├── docs/
│
├── lib/
│
├── services/
│   ├── ai/
│   ├── download/
│   ├── media/
│   └── web/
│
├── tests/
│
├── utils/
│
├── .env.example
├── .gitignore
├── index.js
├── package.json
└── README.md
```

Cette architecture n'est pas absolument figée : améliore-la si ton analyse démontre qu'une autre structure est meilleure.

---

# 53. MÉTHODE DE DÉVELOPPEMENT OBLIGATOIRE

NE PAS créer tout le bot en une seule fois.

Développer par phases.

## PHASE 1 — AUDIT

Analyser :

```text
hacker_bot
azathot
ZERO TRACE
```

Produire :

```text
AUDIT.md
```

avec :

- fonctionnalités trouvées ;
- commandes trouvées ;
- systèmes trouvés ;
- conflits ;
- dépendances ;
- fonctionnalités à recréer ;
- fonctionnalités à abandonner ;
- architecture recommandée.

NE MODIFIER AUCUN PROJET DE RÉFÉRENCE.

---

# PHASE 2 — ARCHITECTURE

Créer uniquement :

```text
structure
config
package.json
.env.example
README
```

et les dossiers fondamentaux.

Tester que Node.js démarre.

---

# PHASE 3 — CORE

Créer :

```text
startupManager
shutdownManager
commandRegistry
permissionManager
cooldownManager
logger
```

Tester individuellement.

---

# PHASE 4 — LOADER

Créer :

```text
commands/loader.js
commands/handler.js
```

puis les loaders de catégories.

Tester :

```text
commande ajoutée
→ détectée automatiquement
→ registre
→ help
```

---

# PHASE 5 — CONNEXION BAILEYS

Implémenter :

```text
QR
pairing
auth
reconnection
events
shutdown
```

Tester une connexion réelle.

---

# PHASE 6 — COMMANDES DE BASE

Commencer avec :

```text
ping
alive
help
menu
info
profile
```

Puis tester le système complet.

---

# PHASE 7 — PERMISSIONS

Implémenter :

```text
PUBLIC
GROUP_ADMIN
SUDO
OWNER
PREMIUM
```

Tester chaque niveau.

---

# PHASE 8 — ADMIN / GROUP

Migrer progressivement les commandes du Hacker Bot et Azathot.

Ne pas copier les bugs.

Réécrire proprement.

---

# PHASE 9 — MEDIA / DOWNLOAD

Ajouter progressivement les services média.

Chaque provider doit être isolé.

---

# PHASE 10 — GAMES / FUN

Ajouter les jeux et fonctionnalités récréatives.

---

# PHASE 11 — IA

Construire le système provider :

```text
AIProvider
OpenAI
OpenRouter
Gemini
Groq
DeepSeek
Cerebras
HCN
```

Les providers indisponibles ne doivent pas empêcher le bot de démarrer.

---

# PHASE 12 — ZERO TRACE AGENT

Seulement maintenant intégrer :

- mémoire ;
- intention ;
- commandes dynamiques ;
- capacités natives ;
- providers ;
- personnalité ;
- outils ;
- statistiques.

Le prompt IA doit être généré dynamiquement avec les commandes réellement chargées.

---

# PHASE 13 — DOCUMENTATION

Documenter tout ce qui existe réellement.

Ne jamais documenter une fonctionnalité qui n'est pas implémentée.

---

# PHASE 14 — TEST FINAL

Effectuer :

```text
npm install
npm test
node .
```

Tester :

- connexion ;
- commandes ;
- permissions ;
- aliases ;
- help ;
- loaders ;
- erreurs ;
- mémoire ;
- IA ;
- téléchargement ;
- groupe ;
- owner ;
- shutdown.

---

# 54. RÈGLE CONTRE LES FAUSSES FONCTIONNALITÉS

INTERDIT :

Créer une commande qui répond :

```text
✅ Fonction exécutée
```

alors qu'elle ne fait rien.

Chaque commande doit être réellement fonctionnelle.

Si une API externe est nécessaire :

```text
1. indiquer que l'API est optionnelle ;
2. documenter son installation ;
3. prévoir un fallback ;
4. afficher une erreur claire si elle est absente.
```

---

# 55. RÈGLE CONTRE LES COPIES AVEUGLES

Les projets Hacker Bot, Azathot et ZERO TRACE servent de référence.

Ne pas copier aveuglément :

- anciennes dépendances ;
- code obsolète ;
- mauvaises pratiques ;
- secrets ;
- clés API ;
- bugs ;
- architectures incompatibles.

Réimplémenter proprement les fonctionnalités utiles.

---

# 56. OBJECTIF FINAL

Le résultat doit être un bot WhatsApp qui possède :

```text
✓ Architecture modulaire
✓ Baileys
✓ QR
✓ Pairing
✓ Reconnexion
✓ Startup propre
✓ Shutdown propre
✓ Loader automatique
✓ Registry dynamique
✓ Help dynamique
✓ Handler global
✓ Handlers par catégorie
✓ Require par catégorie
✓ Permissions
✓ Owner
✓ Sudo
✓ Admin groupe
✓ Premium
✓ Cooldowns
✓ Rate limiting
✓ Gestion RAM
✓ Lazy loading
✓ Database
✓ Logs
✓ Error handling
✓ Group management
✓ Moderation
✓ Download
✓ Media
✓ Games
✓ Tools
✓ AI
✓ Agent intelligent
✓ Mémoire IA
✓ Providers IA
✓ Documentation
✓ Configuration facile
✓ Tests
✓ .env
✓ Aucun secret hardcodé
```

Le nombre de commandes doit être important, mais **la qualité et la stabilité sont prioritaires sur le nombre**.

Une commande mal implémentée ne compte pas comme une commande terminée.

---

# 57. PREMIÈRE ACTION À EFFECTUER

NE CODE PAS ENCORE TOUT LE BOT.

Commence uniquement par :

1. analyser les trois projets de référence ;
2. produire l'audit ;
3. proposer l'architecture finale ;
4. établir la liste des commandes à recréer ;
5. identifier les dépendances ;
6. identifier les fonctionnalités nécessitant des APIs ;
7. identifier les fonctionnalités pouvant fonctionner sans API ;
8. identifier les conflits entre les anciens systèmes ;
9. proposer le plan de migration.

Ensuite, présente-moi le résultat avant de lancer les grosses modifications.

Le projet doit être construit comme un véritable logiciel maintenable, pas comme un énorme fichier de commandes assemblées.

**Auteur / propriétaire : Dieson Parfait.**
**Plateforme : WhatsApp.**
**Framework : Baileys.**
**Runtime : Node.js.**
**Nom :Open Formation Bot.**
**Version initiale : V1.**                        et voilà la config require("dotenv").config();

if (!process.env.GEMINI_API_KEY) 
    {
        console.warn("⚠ GEMINI_API_KEY non exportée");
    }

module.exports = {

    prefix: "@",

    botName: "Hacker Bot",

    creator: "Hacker Génie",

    org: "Area Reform (Open Formation)",

    geminiApiKey: process.env.GEMINI_API_KEY,
    
    deepseekApiKey: process.env.DEEPSEEK_API_KEY,

    hcnApiKey: process.env.HCN_API_KEY,

    geminiModel: "gemini-3.5-flash",

    adminNumber: "33759214464@s.whatsapp.net",

    adminName: "dieson parfait",

    adminLid: "205875633496113@lid",

    debug: true,

    version: "1.0.0",
    
    channelLink:
    "https://whatsapp.com/channel/0029Vb6jt4e4IBhAwdOid40I",

    paths: 
    {

        commands: "./commands",

        adminCommands: "./commands/admin",

        database: "./database",

        planif: "./database/dbcommands/planif/planif.json",


    },
};     mais le bot s'appel open formation bot ; crée un new folder pour faire le projet et parle en francais
