---
tags:
  - jdr-solo
  - mythic-gme-2e
  - mecaniques-jeu
  - gestion-narration
aliases:
  - Listes Threads et Characters (Mythic 2e)
  - Adventure Lists Mythic GME 2e
date: 2026-11-26
---

# Gestion optimale des listes Threads et Characters (Mythic GME 2e)

Dans *Mythic Game Master Emulator Second Edition*, les listes **Threads** (Fils narratifs) et **Characters** (Personnages) constituent la mémoire active de la campagne. Elles ne sont pas de simples journaux de bord : ce sont des **moteurs aléatoires dynamiques** qui orientent les *Random Events* (Événements aléatoires) vers les enjeux actuels du récit.

---

## 1. Nature et contenu des listes

### Liste Threads (Objectifs et enjeux)
Elle recense ce que les personnages joueurs (PJ) cherchent à accomplir ou à résoudre.
* **Critère d'inclusion :** Un objectif actif, une quête, une enquête en cours ou un problème immédiat à régler.
* **Formulation optimale :** Toujours commencer par un **verbe d'action** pour faciliter l'interprétation lors d'un tirage aléatoire (ex. : *« Retrouver l'artefact volé »*, *« Échapper à la garde royale »*, *« Découvrir qui a empoisonné le duc »*).
* **Granularité :** Éviter les objectifs trop vagues (*« Devenir riche »*) ou les micro-tâches triviales (*« Acheter une corde »*). Privilégier des enjeux à moyen terme.

### Liste Characters (Forces agissantes)
Contrairement à son nom, cette liste ne contient pas uniquement des individus. Elle regroupe **toute entité capable d'agir, de réagir ou d'influencer le cours de l'histoire**.
* **PNJ classiques :** Alliés, rivaux, antagonistes, commanditaires (même s'ils ne sont pas physiquement présents dans la scène actuelle).
* **Factions et groupes :** Une guilde, une armée, un culte ou une famille noble.
* **Lieux actifs ou dangers :** Un manoir hanté, une tempête magique, une peste, un vaisseau spatial défaillant.
* **Objets majeurs :** Une épée maudite ou un artefact convoité qui attire les convoitises.
* **Exclusion :** Les PJ eux-mêmes ne figurent jamais dans cette liste (ils disposent de leurs propres résultats dédiés sur la table *Event Focus*, comme *PC Negative* ou *PC Positive*).

---

## 2. Mécanique des sections et du dé progressif

La feuille officielle *Adventure Lists* de la 2e édition révolutionne la gestion par rapport à la 1re édition grâce à un système de **5 sections de 5 lignes** (25 emplacements maximum).

| Section       | Lignes  | Dé à lancer selon le remplissage                                                           |
| :------------ | :------ | :----------------------------------------------------------------------------------------- |
| **Section 1** | 1 à 5   | **1d4** (si seule la section 1 est utilisée : 1-2 = Section 1, 3-4 = relancer ou *Choose*) |
| **Section 2** | 6 à 10  | **1d6** (1-2 = Sec. 1, 3-4 = Sec. 2, 5-6 = relancer ou *Choose*)                           |
| **Section 3** | 11 à 15 | **1d8** (1-2 = Sec. 1, 3-4 = Sec. 2, 5-6 = Sec. 3, 7-8 = relancer)                         |
| **Section 4** | 16 à 20 | **1d10** (1-2 = Sec. 1, ..., 7-8 = Sec. 4, 9-10 = relancer)                                |
| **Section 5** | 21 à 25 | **1d10** (1-2 = Sec. 1, 3-4 = Sec. 2, 5-6 = Sec. 3, 7-8 = Sec. 4, 9-10 = Sec. 5)           |

### Résolution d'un tirage
1. **Déterminer la section :** Lancer le dé correspondant à la dernière section contenant au moins une entrée.
2. **Déterminer la ligne :** Lancer **1d10** (1-2 = ligne 1, 3-4 = ligne 2, 5-6 = ligne 3, 7-8 = ligne 4, 9-10 = ligne 5).
3. **Gérer les cases vides (*Choose*) :** Si le résultat tombe sur un emplacement vide (ou un résultat de section supérieur au nombre de sections actives), le joueur obtient **Choose** : il choisit librement l'élément le plus cohérent avec la scène en cours.

---

## 3. Le système de pondération (Weighting)

C'est la mécanique clé de Mythic 2e pour garantir la cohérence narrative sans scriptage.

* **Principe :** Un élément (Thread ou Character) peut être inscrit **plusieurs fois** dans la liste (jusqu'à **3 occurrences maximum** par élément).
* **Effet mécanique :** Plus un élément apparaît souvent, plus sa probabilité d'être sélectionné lors d'un *Random Event* augmente.
* **Quand ajouter un doublon :** À la fin d'une scène (phase de *Bookkeeping*), si un PNJ a joué un rôle majeur ou si un objectif a fortement progressé ou généré de la tension, on l'inscrit une deuxième (voire une troisième) fois sur la prochaine ligne libre.

---

## 4. Cycle de vie et entretien (Bookkeeping)

L'entretien s'effectue **exclusivement à la fin de chaque scène**. Une liste mal entretenue dilue les événements aléatoires et fait perdre le fil de l'intrigue.

### Étape 1 : Ajout et pondération
* Ajouter les nouveaux objectifs découverts et les nouveaux acteurs rencontrés qui ont vocation à revenir.
* Dupliquer les éléments qui ont été au cœur de l'action durant la scène qui vient de s'achever (plafond à 3 mentions).

### Étape 2 : Élagage (Suppression)
* **Threads :** Rayer tout objectif accompli, échoué définitivement ou abandonné par le PJ.
* **Characters :** Rayer tout personnage mort, neutralisé, ou qui n'a plus aucune raison narrative d'interagir avec l'histoire (ex. : un aubergiste d'un village que le PJ quitte définitivement).
* *Règle d'or :* Si vous ne voulez pas qu'un élément surgisse dans un événement aléatoire, retirez-le de la liste.

### Étape 3 : Réorganisation et nettoyage (Clean Up / Condense)
Lorsque des lignes sont rayées, des trous apparaissent. Deux options s'offrent au joueur lors d'une pause narrative ou d'un changement d'acte :
* **Conserver les trous temporairement :** Cela augmente mathématiquement la fréquence des résultats *Choose*, offrant plus de contrôle narratif au joueur pendant les phases de transition.
* **Condenser la liste (lors d'un changement de chapitre) :** Réécrire la liste au propre en supprimant les espaces vides et en **réduisant la pondération** (passer les éléments inscrits 3 fois à 2 fois, et ceux inscrits 2 fois à 1 fois). Cela permet aux anciens enjeux de s'estomper naturellement au profit des nouveaux.

---

## 5. Bonnes pratiques et gestion des campagnes longues

* **Taille idéale au démarrage :** Commencer l'aventure avec **2 à 4 Threads** et **3 à 5 Characters**. Trop peu d'entrées entraîne trop de *Choose* ; trop d'entrées dès le départ disperse l'intrigue.
* **Listes multiples (Multi-Lists) :** Pour les campagnes au long cours ou les bacs à sable (*sandboxes*), Mythic 2e recommande de créer des listes dédiées par région, par faction ou par arc narratif. On active uniquement la liste correspondant au contexte géographique ou narratif actuel du PJ.
* **Ne pas surcharger :** Maintenir idéalement les listes actives dans les **2 à 3 premières sections** (entre 5 et 15 entrées au total, doublons inclus) pour garder un rythme soutenu et des rappels fréquents des enjeux principaux.

---

## Liens connexes
* [[Mythic GME 2e - Chaos Factor et Scenes]]
* [[Mythic GME 2e - Random Events et Meaning Tables]]
* [[JDR Solo - Structurer une campagne bac à sable]]