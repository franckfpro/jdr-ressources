---
tags: [jdr-solo, mythic-gme-2e, methodologie, zettelkasten]
date-creation: 2026-11-26
---

# Boucle de Jeu - Mythic GME 2e

La boucle de jeu de Mythic GME 2e fonctionne comme un dialogue permanent entre l'intention du joueur, l'état du Chaos Factor et les réponses du système d'émulation.

```mermaid
graph TD
    A[1. Établir la Scène] --> B[2. Action / Intention du PJ]
    B --> C{3. Interroger le Destin}
    C -->|Réponse / Événement| D[4. Mettre à jour l'État]
    D --> E{5. Condition de Fin de Scène ?}
    E -->|Non| B
    E -->|Oui| F[6. Résolution de Scène & Bilan]
    F --> A

```

## 1. Établir la Scène (Scene Setup)
Au début de chaque scène, le joueur définit le contexte :
* **Définition :** Quel est l'objectif du personnage dans cette scène ? Où se trouve-t-il ?
* **Jet de Modification de Scène (Scene Check) :** Lance un dé pour déterminer si la scène se déroule comme prévu ou si elle est modifiée (Interruption, Scène altérée).
* **Fixer le Facteur de Chaos (Chaos Factor) :** Ajuste la valeur actuelle du Facteur de Chaos selon la tension narrative (généralement entre 3 et 6).

## 2. Action et Intention du Personnage (Player Action)
Le joueur joue son personnage de manière classique, en décrivant ses actions, ses choix et ses déplacements en réaction à l'environnement actuel.

## 3. Interroger le Destin (Fate Check)
Dès qu'une incertitude surgit (action risquée, réaction d'un PNJ, découverte d'un indice), le joueur pose une **Question Oui/Non**.
* **Évaluation de la Probabilité :** Choisir l'échelle de probabilité (de *Impossible* à *Certain*).
* **Jet sur la Matrice du Destin :** Utiliser le Facteur de Chaos et la probabilité pour obtenir un résultat.
* **Vérification des Événements Aléatoires (Random Events) :** Si les dés de la Matrice du Destin affichent des doubles (et que le chiffre est inférieur ou égal au Facteur de Chaos), un **Événement Aléatoire** se déclenche (Focus + Action + Sujet) avant ou en plus de la réponse.

## 4. Mettre à jour l'État (State Update)
Intégrer immédiatement la réponse de la Matrice du Destin dans la fiction :
* **Si Oui/Non :** Fait progresser l'intrigue ou bloque le personnage.
* **Modification des listes :** Mettre à jour les **Threads** (fils d'ariane / quêtes) et les **Characters** (PNJ) si de nouveaux éléments apparaissent.
* **Ajustement du Facteur de Chaos :** Augmenter ou diminuer le Chaos Factor en fin de scène selon le contrôle exercé par les personnages (victoires, défaites, chaos ambiant).

## 5. Résolution et Clôture de Scène (Scene Resolution)
La scène se poursuit jusqu'à ce que l'objectif soit atteint ou qu'un événement narratif majeur vienne naturellement clore la séquence.
* Le joueur détermine comment la scène se termine.
* Bilan rapide pour préparer la transition vers la scène suivante.

