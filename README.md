# LAB-16 — Inspection HTTPS Android : désactivation du SSL Pinning avec Objection + proxy (Burp/mitmproxy)
Analyste : lina haoufadi


# Étape 1 — Installer Objection et Frida côté PC

**Objectif :** Installer et vérifier Objection + Frida afin de pouvoir instrumenter l’application Android et réaliser une inspection HTTPS.

**Description (image) :** Vérification / installation des prérequis et lancement des commandes liées à l’outillage.
<img width="947" height="343" alt="Installation et vérification Objection/Frida" src="https://github.com/user-attachments/assets/4ead88e5-adea-4ec6-aa23-aab5c53ad057" />

**Objectif :** Confirmer que les outils sont accessibles depuis le terminal.

**Description (image) :** Résultats d’exécution / messages de réussite après installation.
<img width="535" height="182" alt="Vérification des outils" src="https://github.com/user-attachments/assets/43de83b1-a9a9-40fb-8694-9a1fdf4b63bf" />

**Objectif :** Installer Frida (et/ou vérifier sa présence) pour la phase d’instrumentation.

**Description (image) :** Commandes d’installation et sortie correspondante.
<img width="391" height="71" alt="Installation de Frida" src="https://github.com/user-attachments/assets/68301410-b951-4ff2-a7d8-53163dbe5940" />

**Objectif :** Lancer / configurer les composants nécessaires à l’injection (côté PC).

**Description (image) :** Exemples de commandes et configuration de base.
<img width="461" height="460" alt="Configuration Objection/Frida" src="https://github.com/user-attachments/assets/c9869511-1f8f-49b3-82c6-6fe019de2988" />

**Objectif :** Contrôler que Frida fonctionne correctement avant de passer à l’appareil.

**Description (image) :** Preuves visuelles que l’environnement est prêt.
<img width="358" height="73" alt="État prêt pour l’instrumentation" src="https://github.com/user-attachments/assets/6a362d0a-5a62-46a8-a4fd-684b6abb4ad2" />



# Étape 2 — Préparer l’appareil et démarrer frida-server

**Objectif :** Préparer le téléphone (connexion ADB) et démarrer le serveur Frida pour permettre l’instrumentation.

**Description (image) :** Démarrage / transfert et lancement de frida-server sur l’appareil.
<img width="425" height="168" alt="Préparation et démarrage de frida-server" src="https://github.com/user-attachments/assets/b696a41d-a1dc-437a-8362-e72b7fa8457b" />

**Objectif :** Vérifier que l’appareil est bien détecté et que Frida est joignable depuis le PC.

**Description (image) :** Statut de connexion (ADB/port) et confirmation de disponibilité.
<img width="952" height="189" alt="Vérification de la connexion" src="https://github.com/user-attachments/assets/1340a3e3-c17e-4989-ba7c-c4aa950a5443" />

**Objectif :** Confirmer qu’une session peut être établie avant de lancer Objection.

**Description (image) :** Sorties montrant le bon fonctionnement côté appareil et l’accessibilité de l’instrumentation.
<img width="1099" height="759" alt="Session frida opérationnelle" src="https://github.com/user-attachments/assets/91a096d3-b6d2-4291-b195-fefb58574b04" />


# Étape 3 — Lancer l’app avec Objection et désactiver le pinning

**Objectif :** Démarrer l’application sous Objection et appliquer la désactivation du SSL Pinning.

**Description (image) :** Commandes Objection et activation du mode d’instrumentation pour contourner le pinning.
<img width="671" height="76" alt="Lancement via Objection" src="https://github.com/user-attachments/assets/e5ea6fe6-d259-49fe-961b-b3903de73b26" />

**Objectif :** Vérifier que le trafic HTTPS est inspectable via le proxy (Burp/mitmproxy).

**Description (image) :** Preuve que la désactivation du pinning fonctionne (trafic intercepté / absence de blocage TLS).
<img width="766" height="509" alt="Vérification de l’inspection HTTPS" src="https://github.com/user-attachments/assets/7f3fc67b-a3d0-4248-81bd-f0836646dd13" />


## Conclusion
Ce LAB montre le workflow complet pour inspecter le trafic HTTPS d’une application Android en contournant le SSL Pinning : installation et vérification des outils (Objection/Frida), préparation de l’appareil avec frida-server, puis lancement de l’app avec désactivation du pinning. Une fois la configuration correcte, le trafic peut être intercepté et analysé efficacement via un proxy (Burp Suite ou mitmproxy).

