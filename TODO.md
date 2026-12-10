# Reste à faire

État au 10/12/2026 : notebooks 01 à 04, rapport PDF, requirements et fichiers `ai_governance/` sont sur la branche `week3-week4-final` (PR #2).

## Niels

- [ ] **PROMPT_LOG.md** : vérifier l'entrée 1 (coller le vrai prompt utilisé pour le notebook 01) et ajouter 1 ou 2 vraies interactions de plus (entrées 4 et 5). Il faut 4 à 6 entrées au total.
- [ ] Relire le rapport `report/Report_Group_01.pdf` en entier et vérifier que les chiffres correspondent aux notebooks.
- [ ] Préparer les slides de l'oral (texte prêt dans `Documents/btc_pred_oral.md`, 10 slides, figures dans `reports/`).

## Anselme

- [ ] Relire et approuver la PR #2, puis la merger dans `main`.
- [ ] **AI_AUDIT.md**, entrée 5 : une vraie erreur d'IA trouvée dans tes modules (ce que l'IA a produit, comment tu l'as vue, ce que tu as corrigé). Au moins une par étudiant, sinon c'est pénalisé.
- [ ] **PROMPT_LOG.md**, entrée 3 : le vrai prompt utilisé pour `02_baseline.ipynb`, avec ses contraintes.
- [ ] Relire `03_models.ipynb` (ton module) pour pouvoir l'expliquer à l'oral : pourquoi le modèle de la semaine 1 échoue, pourquoi des ratios, pourquoi Ridge.

## Les deux

- [ ] Valider la répartition des modules dans `CONTRIBUTIONS.md` (1 et 4 pour Niels, 2 et 3 pour Anselme) ou la changer.
- [ ] Vérifier la reproductibilité depuis un clone propre : `pip install -r requirements.txt`, puis lancer les notebooks 01 à 04 dans l'ordre depuis `notebooks/`. Les résultats doivent être les mêmes (test 2024 : baseline 3 479, Ridge 3 185).
- [ ] Faire le zip Moodle **`Group_01_DS_Project.zip`** :
  ```
  requirements.txt
  notebooks/          (+ data/ et reports/ pour que les chemins relatifs marchent)
  report/Report_Group_01.pdf
  ai_governance/CONTRIBUTIONS.md
  ai_governance/PROMPT_LOG.md
  ai_governance/AI_AUDIT.md
  ```
  Ne pas mettre ce `TODO.md` dans le zip.
- [ ] Répéter l'oral une fois en se chronométrant (environ 10 min), apprendre les chiffres clés : 3 125, 5 340, 2 858, 3 479 → 3 185 (−8,4 %).
