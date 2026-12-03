# Surveillance du cockpit ASTRELAN (astrion.astrelan.fr)

Toutes les 5 minutes, GitHub vérifie que le cockpit, l'espace client, le serveur et la base Supabase répondent,
et que l'ancienne adresse astrelan.com mène toujours au cockpit. Il vérifie aussi que le site public
www.astrelan.fr répond et que sa mise à jour automatique depuis Framer passe toujours.
En cas de panne, le contrôle échoue et GitHub envoie un e-mail au propriétaire du dépôt.

- Aucun secret : seules des adresses publiques sont appelées.
- Historique des contrôles : onglet **Actions**.
- Dépôt public pour que les contrôles soient gratuits et illimités.
