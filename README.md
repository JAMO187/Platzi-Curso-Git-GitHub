
# ->  Git y GitHub

# -> Configuracion de cuenta
```
git config --global user.name "JAMO187"
git config --global user.email jaime.marin@inetum.com
```

create a new repository on the command line
```
echo "# Platzi-Curso-Git-GitHub" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/JAMO187/Platzi-Curso-Git-GitHub.git
git push -u origin main
```

push an existing repository from the command line

```
git remote add origin https://github.com/JAMO187/Platzi-Curso-Git-GitHub.git
git branch -M main
git push -u origin main
```

```
git init
git config --global init.defaultBranch main
git branch -m main
git --help
git config --list

git status
git add testing.txt
git rm --cached testing.txt
git commit -m "nuevo archivo testing"
```

```
git branch: Saber en qué rama me encuentro.
git checkout -b “nombre rama”: Crea una nueva rama y se mueve a ella.
git branch: Lista, crea o elimina ramas
git checkout: Cambia entre ramas
git switch: Cambia entre ramas
git merge: Fusiona ramas (unifica todas las ramas en main)
git branch -D “nombre rama”: Eliminar rama. El una buena práctica después del merge.
```



```
git reset: Este comando devuelve a un commit anterior, eliminando los cambios en el historial como si nunca hubieran ocurrido.
Permite deshacer cambios y mover el puntero HEAD a un commit específico. Hay tres modos principales:
git reset --soft: Mueve HEAD al commit especificado, pero mantiene los cambios en el área de preparación.
git reset --mixed: (Por defecto) Mueve HEAD y deshace los cambios en el área de preparación, pero mantiene los cambios en el directorio de trabajo.
git reset --hard: Mueve HEAD y descarta todos los cambios, tanto en el área de preparación como en el directorio de trabajo.
git revert: Crea un nuevo commit que deshace los cambios de un commit específico. Es útil para deshacer cambios de forma segura en repositorios compartidos.
Estos comandos son útiles para corregir errores o volver a estados anteriores del proyecto de manera controlada, limpieza de historial y manejo de conflictos.
```
nano error.txt clear ls git add . git commit -m "nuevo archivo especial creado" git log clear

```
git revert
git revert"hash commit"
```

Crea un nuevo commit que deshace los cambios del último commit

"Revert "nuevo archivo especial creado" por "autor revert""
```
git log clear ls

nano reset.txt git add . git commit -m "nuevo archivo para reiniciar" git log clear ls

git reset
git reset --hard "hash"
```