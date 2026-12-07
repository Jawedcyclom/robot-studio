# Robot Studio

Appli web (GitHub Pages) qui montre en clair ce que fait le robot de posts TikTok : les 4 comptes, la journée, les clips « hit », les concours.

- Données : chiffrées (AES-256-GCM, même mot de passe que Cyclom Studio), lues dans `clipfrfilm-live` branche `donnees` (`robot.bin`, quelques Ko).
- Le PC écrit l'état toutes les 15 min (`_poster/tableau_donnees.py`, appelé par `etat_robots.py`) → Drive → relevé GitHub → paquet chiffré.
- Aucun argent dans les données.
