# 📘 MANUAL BÁSICO DE GIT POR CONSOLA

## 📌 1. Configuración inicial
```
git config --global user.name "Tu Nombre"
git config --global user.email "tuemail@example.com"
git config --global core.editor nano
```
Ver configuración:
```
git config --list
```

## 📁 2. Crear o clonar repositorio
Crear nuevo repositorio:
```
git init
```
Clonar un repositorio existente:
```
git clone https://github.com/usuario/repositorio.git
```

## 🔍 3. Estado del repositorio
```
git status
git diff
```

## 🧹 4. Agregar y quitar archivos del stage
Agregar:
```
git add archivo.txt
git add .
```
Quitar:
```
git reset archivo.txt
```

## 💾 5. Commits
```
git commit -m "Mensaje del commit"
git commit -am "Mensaje"
git commit --amend
```

## 📜 6. Historial
```
git log
git log --oneline --graph --all
git log archivo.txt
```

## 🌿 7. Ramas
```
git branch
git branch nombre-rama
git checkout nombre-rama
git checkout -b nueva-rama
git branch -d nombre-rama
```

## 🔀 8. Merge y rebase
```
git checkout main
git merge rama-a-unir
git checkout rama
git rebase main
```

## 📤 9. Push y Pull
```
git remote add origin https://github.com/usuario/repositorio.git
git push origin main
git push -u origin nueva-rama
git pull origin main
```

## 💣 10. Deshacer cambios
```
git checkout -- archivo.txt
git clean -f
git checkout <id-commit>
git reset --hard <id-commit>
```

## 🔐 11. Stash
```
git stash
git stash list
git stash apply
git stash drop
```

## 🕵️ 12. Información y ayuda
```
git help
git help <comando>
```