# La sécurité des mots de passe : Groupe 10

Deux dossiers : `rapport/` et `presentation/`.
Chacun contient `main.tex` (page de titre avec logo ENTA, introduction, plan,
conclusion, références) et **4 fichiers dans `chapitres/`, un par axe**.

| Fichier        | Contenu                                                        | Responsable |
|----------------|----------------------------------------------------------------|-------------|
| `main.tex`     | Introduction, plan, conclusion, références                     |             |
| `chapitres/axe1.tex`  | Axe 1 : Les risques et les menaces                             |             |
| `chapitres/axe2.tex`  | Axe 2 : Les caractéristiques d'un mot de passe sécurisé        |             |
| `chapitres/axe3.tex`  | Axe 3 : Les techniques de protection et de gestion             |             |
| `chapitres/axe4.tex`  | Axe 4 : Les bonnes pratiques et les stratégies de sécurisation |             |

## Règles simples
- Chacun modifie **uniquement son fichier d'axe** (rapport + présentation).
- `main.tex` : une seule personne (introduction, plan, conclusion, références).
- Les fichiers `chapitres/axeN.tex` ne contiennent **pas** de préambule : juste le contenu.
- Images de la présentation : `presentation/images/`.

## Git
```bash
git checkout -b axeN
git add . && git commit -m "Axe N"
git push origin axeN        # puis Pull Request vers main
```

## Compiler
```bash
cd rapport && pdflatex main.tex && pdflatex main.tex
cd presentation && pdflatex main.tex
```
