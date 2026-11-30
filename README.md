# Atelier de transmissions ciblées (IFSI)

Outil pédagogique d'aide à la rédaction de **transmissions ciblées** selon la méthode **DAR** (Donnée · Action · Résultat). On saisit une situation, l'outil vérifie l'écriture et propose plusieurs mises en forme en langage soignant.

Pensé pour l'**apprentissage** : données fictives uniquement, aucune donnée de patient réel.

## Ce que fait l'outil

- **Structure** la saisie selon DAR (cible, données, actions, résultats) et selon les macrocibles d'entrée / de sortie.
- **Repère les jugements de valeur** (« agréable », « va mieux », « agité »…) et invite à les remplacer par un observable ou par les propos du patient.
- **Signale les franchissements de périmètre** : un terme qui relève du diagnostic ou de la décision médicale (« pneumopathie », « prescrire »…) est marqué comme relevant du médecin, pas de l'infirmier.
- **Propose un diagnostic infirmier** pertinent quand la situation s'y prête (rôle propre).
- **Met en forme** deux versions : structurée (relève) et narrative (dossier), horodatées et signées.
- Copier / Télécharger (.txt) / Imprimer.

## Principes de conception

- **Déterministe, pas d'IA en ligne.** L'outil structure, vérifie et met en forme ; il ne fabrique jamais une donnée clinique. C'est ce qui garantit l'absence d'hallucination, essentielle pour un objet à portée médico-légale.
- **Tout en local.** Aucune donnée ne quitte le navigateur : aucun serveur, aucune requête réseau. Compatible hébergement statique (GitHub Pages).
- **Périmètre infirmier.** L'outil reste dans le rôle propre : observation et diagnostic infirmier, jamais diagnostic médical.
- **Human-in-the-loop.** L'étudiant ou l'infirmier reste responsable de ce qu'il valide. L'outil assiste, il ne signe pas.

## Utilisation

Ouvrir `index.html` dans un navigateur. Le bouton **Exemple** remplit une situation type pour découvrir le fonctionnement.

## Publier sur GitHub Pages

1. Créer un dépôt et y déposer `index.html` (et ce `README.md`).
2. Dépôt → **Settings** → **Pages** → Source : branche `main`, dossier `/root`.
3. L'outil est en ligne à `https://<utilisateur>.github.io/<dépôt>/`.

Aucune étape de build : un seul fichier HTML autonome.

## Personnaliser (le vrai cœur de l'outil)

La qualité tient aux **listes de référence**, en haut du `<script>` dans `index.html` :

- `JUGEMENTS` : termes subjectifs à bannir.
- `MEDICAL` : termes relevant du médecin.
- `DIAG_INF` : correspondances mot-clé → diagnostic infirmier suggéré.

Enrichis-les avec le vocabulaire, les abréviations et les règles de ton IFSI. C'est là que l'outil gagne en justesse.

## Limites assumées

L'outil **ne réécrit pas** un texte avec de la compréhension du langage : il met en forme et contrôle ce qui est saisi. La reformulation profonde relève d'une extension optionnelle « mode IA » (branchement d'un modèle avec clé personnelle), volontairement laissée hors de la version de base pour la garder robuste, hors-ligne et sans dépendance.

## Contribuer

Les contributions sont bienvenues, même sans savoir coder : le guide [CONTRIBUTING.md](CONTRIBUTING.md) explique comment faire en 5 minutes. On cherche en particulier l'enrichissement des listes de référence (vocabulaire, diagnostics infirmiers, abréviations). Ouvre une *issue* pour proposer une amélioration, ou une *pull request* pour un changement concret. Garde le principe de base : aucune dépendance, aucun appel réseau, un seul fichier.

## Licence

Distribué sous licence [MIT](LICENSE). Libre d'utilisation, de modification et de rediffusion, y compris par d'autres IFSI ou étudiants.

## Avertissement

Outil d'entraînement à visée pédagogique. Il ne remplace ni les cours, ni les protocoles de l'établissement, ni le jugement professionnel. Ne jamais y saisir de données de patient réel.
