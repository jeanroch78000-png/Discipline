# DISCIPLINE — Agent de suivi de routine

App web **100% locale** (un seul fichier `index.html`, aucune installation) qui suit ton
programme Décembre→Juillet et gamifie ta semaine.

## Lancement
Ouvre simplement `index.html` dans un navigateur (double-clic). Les données sont
sauvegardées dans le navigateur (localStorage) — pense à exporter ta sauvegarde (JSON)
de temps en temps.

## Semaine (Lundi → Samedi) — missions quotidiennes
| Mission | XP |
|---|---|
| 🇩🇪 Allemand 2h45 (feuille blanche 10h-11h, nouvelle notion 11h-11h30, Anki 5 mots + 20 verbes 11h45-13h) | +20 |
| 💼 Finance d'entreprise 2h45 (révisions 14h-14h30, 2 notions 14h30-15h30, certifications 15h45-17h) | +20 |
| 🏋️ Séance de sport du jour (planning complet intégré : Dos/Biceps, Pec/Triceps, Explosivité, Natation, Force, Fractionné) | +20 |
| 📵 Moins de 3h d'écran | +15 |
| 🧠 NoFap | +15 |
| **Bonus journée parfaite (100 %)** | **+10** |

## Système de paliers & niveaux
300 XP par niveau, 4 niveaux par palier :
🥚 Recrue → ⚔️ Discipliné → 🛡️ Guerrier → 🤖 Machine → 🔥 Gladiateur → 👑 Légende

## Dimanche — récupération
Pas de sport, pas d'études. Une **recette à cuisiner** (rotation hebdomadaire de 6 recettes,
+30 XP), rappel des règles du repos et du bilan hebdo.

## Suivi & motivation
- Streak 🔥 de jours à ≥ 70 XP (le dimanche ne casse pas la série si la recette est cuisinée)
- Barre de la semaine, graphique 7 jours, jours parfaits, meilleure série
- 12 badges à débloquer, animations de montée de niveau + confettis
- Objectifs mensuels du programme (décembre → mai) avec le mois en cours mis en avant
- Export / import JSON de sauvegarde

## 🔄 Synchronisation téléphone ↔ PC (nouveau)
- Bouton **☁️ Synchronisation** : crée un **code de synchro** sur l'appareil principal,
  colle-le sur l'autre appareil → les cochages se synchronisent automatiquement
  (envoi ~2s après chaque coche, récupération à l'ouverture et toutes les minutes).
- Service cloud anonyme (jsonblob.com) : aucun compte, accès protégé par le code aléatoire.
- Boutons manuels "Envoyer / Récupérer" et déconnexion par appareil.

## ⚙️ Réglages (nouveau)
- Modifier le **nom** et les **XP** de chaque mission
- **Masquer** une mission (décocher)
- **Ajouter des missions personnalisées** (nom + XP, supprimables)
- Tout l'historique (XP, jours parfaits, séries) est recalculé automatiquement ;
  le seuil de "jour parfait" et de streak suit le total configuré (70 % pour la série).
