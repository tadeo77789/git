
## ¿Qué es Git?
**Git** es un sistema de control de versiones que permite guardar el historial de cambios de un proyecto y trabajar de forma colaborativa sin perder información.

### Características de Git
- Guarda versiones de tu código sin sobrescribir.
- Permite volver a versiones anteriores si algo falla.
- Facilita el trabajo en equipo con ramas (branches).
- Controla quién hizo cada cambio y cuándo.
- Permite fusionar código de diferentes autores.

## ¿Qué es GitHub?
**GitHub** es una plataforma en la nube que guarda repositorios de Git y permite colaborar, compartir y gestionar proyectos.

### Características de GitHub
- Guarda repositorios online.
- Permite colaborar con otras personas.
- Facilita el manejo de issues, proyectos y documentación.
- Integra herramientas CI/CD.
- Permite forking, pull requests y revisiones de código.

## Configuración básica

-   `git config --global user.name "Tu Nombre"`
![alt text](image-4.png)
-   `git config --global user.email "tu@email.com"`
![alt text](image-5.png)
-   `git config --list`
![alt text](image-6.png)

## Crear / inicializar repositorios

-   `git init`
![alt text](image-1.png)
-   `git clone https://github.com/usuario/repositorio.git`
-   `git clone git@github.com:usuario/repositorio.git`

## Estado / seguimiento

-   `git status`
![alt text](image-3.png)
![alt text](image.png)
-   `git add archivo.txt`
-   `git add .`
![alt text](image-2.png)
-   `git restore archivo.txt`
-   `git restore --staged archivo.txt`

## Commits

-   `git commit -m "Mensaje del commit"`
![alt text](image-7.png)
-   `git commit -a -m "Commit de todos los archivos modificados (tracked)"`
-   `git commit --amend -m "Mensaje corregido"`

## Historial / ver cambios

-   `git log`
-   `git log --oneline --graph --decorate --all`
-   `git show <hash>`
-   `git diff`
-   `git diff --staged`
-   `git blame archivo.txt`

## Ramas (branches)

-   `git branch`
-   `git branch -a`
-   `git branch nombre-rama`
-   `git checkout nombre-rama`
-   `git switch nombre-rama`
-   `git checkout -b nombre-rama`
-   `git switch -c nombre-rama`
-   `git merge nombre-rama`
-   `git branch -d nombre-rama`
-   `git branch -D nombre-rama`

## Trabajar con remotos

-   `git remote -v`
-   `git remote add origin https://github.com/usuario/repositorio.git`
-   `git fetch origin`
-   `git pull origin main`
-   `git pull --rebase origin main`
-   `git push origin main`
-   `git push -u origin nombre-rama`
-   `git push --force-with-lease`

## Rebase / reescritura

-   `git rebase nombre-rama`
-   `git rebase -i HEAD~3`
-   `git reset --soft HEAD~1`
-   `git reset --mixed HEAD~1`
-   `git reset --hard HEAD~1`

## Revert / recuperar

-   `git revert <hash>`
-   `git reflog`
-   `git stash`
-   `git stash save "mensaje opcional"`
-   `git stash list`
-   `git stash pop`
-   `git stash apply`

## Tags

-   `git tag v1.0.0`
-   `git tag -a v1.0.0 -m "release 1.0.0"`
-   `git push origin v1.0.0`
-   `git push --tags`

## Búsqueda / ayuda

-   `git help <comando>`
-   `git --version`

## Avanzados / recuperación

-   `git cherry-pick <hash>`
-   `git bisect start`
-   `git bisect bad`
-   `git bisect good`
-   `git fsck`
-   `git gc`
-   `git clean -fd`
-   `git ls-files`
-   `git archive --format=zip --output=../repo.zip HEAD`

## Submódulos y worktrees

-   `git submodule add https://github.com/otro/repo.git path/submod`
-   `git submodule update --init --recursive`
-   `git worktree add ../w-t another-branch`

## GitHub CLI (gh)

-   `gh auth login`
-   `gh repo create usuario/nombre-repo --public`
-   `gh repo clone usuario/nombre-repo`
-   `gh pr create --fill --base main --head mi-rama`
-   `gh pr checkout 123`
-   `gh issue create -t "titulo" -b "descripcion"`
