---
name: memory-validator
description: "Use when you need to list pending memory validations across Hermes agents and approve or reject them per agent."
category: productivity
---

# Memory Validator Plugin

## Présentation

Le plugin **memory-validator** comble une lacune de Hermes : il n'existe aucun outil intégré pour lister les demandes de validation de mémoire en attente (background review, auto-amélioration, etc.) et les approuver ou rejeter agent par agent.

Ce plugin fournit :

1. **Lister** l'ensemble des demandes de validation de mémoire en attente dans Hermes, avec l'agent concerné, la nature de la modification (add / patch / remove), et le contenu proposé.
2. **Valider ou rejeter** chaque demande, agent par agent, soit manuellement, soit en mode automatique (auto-validation) selon des règles configurables par agent.
3. **Éviter** l'affichage intempestif de ces messages sur les canaux Telegram des agents dont le profil a `system_messages_to_home_channel: true`.

## Pourquoi ce plugin

Lorsqu'un agent Hermes (ex. Lina) effectue une revue de mémoire en arrière-plan, les modifications proposées sont mises en attente et un message système est émis sur le canal home (souvent Telegram). Sans outil dédié, l'utilisateur doit deviner ce qui est en attente et n'a aucun moyen centralisé de trancher.

## Installation

Déposer ce fichier `SKILL.md` (et ses éventuels scripts de support) dans le répertoire `skills/` d'un profile Hermes, ou dans le répertoire skills configuré par `skills.create_dir`.

Aucune dépendance externe n'est requise. Le plugin s'appuie uniquement sur l'outil `memory` de Hermes (add / patch / remove) et sur la lecture des fichiers de configuration des profils (`/opt/data/profiles/<nom>/config.yaml`).

## Utilisation

### Lister les demandes en attente

Le plugin scanne les profils et les fichiers de mémoire pour identifier les modifications de mémoire non encore confirmées. Il affiche pour chaque demande :

- Agent cible (ex. `lina`, `default`)
- Type d'opération : `add`, `patch`, `remove`
- Texte proposé (ou ancien texte pour un patch)
- Limite de caractères et statut actuel

### Valider / Rejeter

Pour chaque demande listée, l'utilisateur peut choisir :

- `auto-valider` : appliquer immédiatement via `memory` (add/patch/remove)
- `rejeter` : ignorer la demande
- `reporter` : laisser en attente pour une décision ultérieure

Le choix peut être différencié par agent (ex. auto-valider pour Lina, rejeter pour un autre agent).

### Configuration par agent

Exemple dans `config.yaml` d'un profil :

```yaml
memory_validator:
  auto_approve: false          # désactive l'auto-validation globale
  per_agent:
    lina:
      auto_approve: true       # auto-valide les demandes de Lina
    default:
      auto_approve: false      # validation manuelle pour le profil par défaut
  suppress_telegram_notices: true  # n'affiche pas les messages de revue sur Telegram
```

## Fichiers du plugin

- `SKILL.md` : ce fichier
- `scripts/validate_memory.py` (optionnel) : script CLI pour lister et appliquer les validations

## Limitations

- L'outil `memory` de Hermes ne permet pas de lister les entrées existantes ; le plugin s'appuie donc sur la lecture directe des fichiers de mémoire (`/opt/data/memory/`, `/opt/data/profiles/<nom>/memories/`, etc.) et sur l'outil `memory` pour appliquer les changements.
- Aucune persistance d'état des décisions n'est intégrée dans cette première version ; les choix sont pris à la volée par l'utilisateur.

## Sécurité

Aucune clé API ni credential n'est manipulé par ce plugin. Il agit uniquement sur les entrées de mémoire texte.