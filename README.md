# Lab : Audit de Sécurité Mobile & Triage de Vulnérabilités (BeVigil & Yaazhini)

Ce dépôt contient l'arborescence complète, les outils de traçabilité, les guides et les templates nécessaires pour réaliser le **Lab d'Audit de Sécurité Mobile**.

> [!IMPORTANT]
> **Périmètre & Éthique**
> Ce lab s'inscrit dans un cadre strictement légal et défensif. Il est formellement interdit de tenter d'exploiter les vulnérabilités découvertes, de réaliser des tests intrusifs ou de cibler des applications non autorisées. Toutes les clés et secrets trouvés doivent être **masqués** dans vos rapports.

---

## 🎯 Objectifs Pédagogiques

* **Organiser** un audit défensif structuré d'une application mobile.
* **Collecter** des signaux d'exposition externes et internes avec les outils **BeVigil** (OSINT/externe) et **Yaazhini** (statique/interne).
* **Trier & Analyser** les résultats pour éliminer les faux positifs et fusionner les doublons.
* **Corréler** vos constats avec le standard industriel **OWASP MASVS** (Mobile Application Security Verification Standard).
* **Produire** un rapport d'audit synthétique, professionnel et exploitable.

---

## 📂 Structure du Projet (Workspace)

Le projet respecte l'arborescence professionnelle suivante :
```text
lab-mobile-security/
├── 00-scope/
│   ├── scope.md             # Définition du cadre légal et du périmètre
│   └── targets.txt           # Liste des domaines cibles (Option B) ou APK (Option A)
├── 01-bevigil/
│   └── bevigil_export.json   # Fichier d'export brut des données de BeVigil
├── 02-yaazhini/
│   └── yaazhini_notes.md     # Notes détaillées d'analyse de l'APK via Yaazhini
├── 03-triage/
│   ├── triage.csv            # Fichier de triage normalisé (10 lignes minimum)
│   └── owasp_mapping.md      # Mapping et justifications avec les règles OWASP
├── 04-report/
│   └── rapport_final.md      # Rapport d'audit de sécurité final
├── analyse_info.txt          # Métadonnées de l'audit (Analyste, dates, outils...)
└── commands.log              # Log historique de toutes les commandes exécutées
```

---

## 🔄 Workflow de l'Audit

```text
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Préparation    │────▶│  Analyse avec  │────▶│  Analyse avec   │────▶│     Triage     │
│  & Périmètre    │     │    BeVigil      │     │    Yaazhini     │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘     └────────┬────────┘
                                                                                  │
                                                                                  ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Nettoyage     │◀───│   Rédaction     │◀────│   Corrélation   │◀────│  Normalisation │
│   & Clôture     │     │    Rapport      │     │     OWASP       │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘     └─────────────────┘
```

---

## 🚀 Guide Étape par Étape

### Étape 0 : Définition du Périmètre (Task 0)
1. Remplissez le fichier [`00-scope/scope.md`](./00-scope/scope.md) pour y indiquer les détails de la cible, le propriétaire, l'autorisation, et les limites éthiques.
2. Pour les cibles sous forme de domaines (Option B), listez-les dans [`00-scope/targets.txt`](./00-scope/targets.txt).

### Étape 1 : Initialisation du Workspace & Traçabilité (Task 1 & 2)
1. Renseignez le fichier principal [`analyse_info.txt`](./analyse_info.txt) avec votre nom, les versions des outils et les métadonnées système.
2. Si vous auditez un APK, copiez le fichier dans le dossier `00-scope/`, calculez son hash SHA-256 et inscrivez-le dans `analyse_info.txt` :
   * **PowerShell** :
     ```powershell
     $hash = Get-FileHash -Path "00-scope\nom_app.apk" -Algorithm SHA256
     $hash.Hash
     ```
3. Consignez chaque commande exécutée (ex: copie, création de dossier) dans le journal [`commands.log`](./commands.log).

### Étape 2 : Analyse Externe avec BeVigil (Task 3)
1. Accédez au portail web BeVigil et créez un projet `LAB-BEGINNER-[DATE]`.
2. Recherchez l'application mobile cible ou le domaine autorisé.
3. Explorez le Dashboard, les onglets **Assets**, **Endpoints**, **URLs**, et les technologies.
4. Exportez le rapport au format JSON et enregistrez-le sous le nom [`01-bevigil/bevigil_export.json`](./01-bevigil/bevigil_export.json).

### Étape 3 : Analyse Interne avec Yaazhini (Task 5 & 6)
1. Lancez Yaazhini (GUI, exécutable Windows ou script Python) sur l'APK de test :
   * **Commande CLI (Exécutable)** :
     ```powershell
     & "chemin\yaazhini.exe" -apk "00-scope\application.apk" -output "02-yaazhini"
     ```
   * **Commande CLI (Python)** :
     ```bash
     python yaazhini.py --apk 00-scope/application.apk --output 02-yaazhini
     ```
2. Parcourez le rapport de scan (fichiers HTML ou JSON générés).
3. Remplissez le fichier [`02-yaazhini/yaazhini_notes.md`](./02-yaazhini/yaazhini_notes.md) avec **au moins 5 éléments d'exposition** (secrets, endpoints hardcodés, configurations manifest de type `debuggable`, `allowBackup`, permissions suspectes).
4. **Attention** : Remplacez les secrets réels (mots de passe, clés d'API) par le tag `[MASQUÉ]`.

### Étape 4 : Triage, Normalisation et Dédoublonnage (Task 7)
1. Comparez les résultats de BeVigil et Yaazhini.
2. Identifiez les constats uniques et fusionnez les doublons (ceux apparaissant dans les deux sources, en combinant leurs preuves).
3. Remplissez le fichier [`03-triage/triage.csv`](./03-triage/triage.csv) avec **au moins 10 lignes**. Si vous avez moins de 10 constats, ajoutez des lignes **"RAS"** (Rien À Signaler) avec des justifications.

### Étape 5 : Corrélation OWASP (Task 8)
1. Associez au moins 5 constats de votre triage à des exigences **OWASP MASVS** (ex: `MASVS-STORAGE-1`, `MASVS-NETWORK-1`).
2. Remplissez le fichier [`03-triage/owasp_mapping.md`](./03-triage/owasp_mapping.md) en justifiant chaque association en une phrase concise.
3. Reportez la référence OWASP correspondante dans le fichier [`triage.csv`](./03-triage/triage.csv).

### Étape 6 : Rédaction du Rapport Final (Task 9)
1. Complétez le document [`04-report/rapport_final.md`](./04-report/rapport_final.md) qui servira de livrable pour l'enseignant.
2. Il doit contenir un résumé exécutif court, la fiche détaillée de vos 5 constats prioritaires, une liste de vos faux positifs justifiés et 3 recommandations d'actions prioritaires pour les développeurs.

---

## 🛠️ Dépannage (Troubleshooting)

* **Yaazhini ne se lance pas ou renvoie une erreur de permission** : Vérifiez que l'invite de commande dispose de droits suffisants ou utilisez l'interface utilisateur graphique (GUI) si fournie.
* **BeVigil ne renvoie aucun résultat** : C'est normal sur certaines applications personnalisées non publiées sur le Google Play Store. Dans ce cas, concentrez-vous sur l'analyse statique locale avec Yaazhini et documentez le manque d'exposition externe dans le triage avec des mentions "RAS".
