git init

git status

git add

git commit -m "two files added"

git commit --amend -m"new files..." modifie le nom

git add index.html readme.md

git commit -m "new burger called 'le royal'"

git log :q pour sortir // git log --pretty=oneline mettre sur une ligne

git checkout (id commit) pour consulter / revenir à une version précédente

git checkout main pour revenir sur la version principale

git log --graph --abbrev-commit --decorate pour faire un graphe

git reset --hard HEAD~(n) supprime n dernier commit

git revert 

git rev-list --count HEAD

// TP 2
git branch devellopp

git branch -m (nom ancien) (nom nouveau)

git checkout (nom)

git checkout -b nom-de-votre-nouvelle-branche pour creer une branche et passer direct à celle ci

git add

git commit -m "Drinks added..."

git checkout develop pour se mettre dans la branche develop

git merge feature/drink-list pour fusionner cette branche dans celle de develop

git branch liste toutes les listes

git log --graph --abbrev-commit --decorate

git checkout -b nom-de-votre-nouvelle-branche

git add readme2.md

git commit -m "README.md file added"

git checkout develop

git add readme2.md

git commit -m "README.md file added"

git merge docs/readme-file