# Politique de sécurité

## Signaler une vulnérabilité

**N'ouvrez pas d'issue publique pour une faille de sécurité.**
Utilisez le signalement privé de GitHub : onglet **Security › Report a vulnerability** de ce dépôt.

Indiquez : version, système, étapes de reproduction, impact. Réponse visée sous 7 jours.

## Périmètre

- Application desktop (Windows, Linux) et son serveur local.
- Application web mobile et serveur de signalisation.
- Intégrité des fichiers (SHA-256), appairage, appareils de confiance.

## Principes

- Les fichiers ne transitent jamais par un serveur : le serveur de signalisation n'échange que les informations de connexion.
- Aucune télémétrie, aucun compte.
- Aucun secret (clé, certificat, jeton) n'est stocké dans ce dépôt.
