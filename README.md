
# ->  Git y GitHub

# -> Configuracion de cuenta
```
git config --global user.name "JAMO187"
git config --global user.email jaime.marin@inetum.com
```
Crear un  repositorio en la Web y edspues clonarla
```
git clone https://github.com/JAMO187/Platzi-Curso-Git-GitHub.git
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
git log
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

-> COMO AGREGARLE ETIQUETAS A LOS COMMITS
```
git tag > Es como una etiqueta que le puedes aplicar a un commit que ayuda a identificar en un futuro, al aplicar este comando me lista todos los tag creados en la actualidad
-a > El flag -a indica que el tag será anotado
-m > El flag -m permite añadir un mensaje descriptivo al tag.
-d > El flag -d Permite borrar el tag escrito. Esto no altera los archivos solo etiqueta
Un flag es una opción o parámetro que modifica el comportamiento de un comando

COMO PODER MOSTRAR LOS DETALLES DE UN TAG

git show > ayuda a mostrar el detalle de un commit o una etiqueta tag y a su vez combinaciones de ramas y archivos.
COMO ALTERTAR Y CHEQUIAR CAMBIOS ANTES DE INTEGRARLOS EN EL MAIN

git checkout > cambiar de una rama o un commit especifico
```


COMO HACER UN PUSH DESDE LA TERMINAL
```
git push: Es el comando usado para enviar (o "empujar") cambios desde tu repositorio local hacia un repositorio remoto.
u: Es la abreviatura de -set-upstream. Este indicador configura la rama remota especificada como la rama "ascendente" (upstream) para la rama local actual. Esto significa que futuras ejecuciones de git push o git pull en esta rama local no necesitarán que especifiques explícitamente la rama y el remoto, porque estarán enlazados.
origin: Es el nombre del remoto al que estás enviando los cambios. Por convención, origin suele referirse al repositorio remoto que clonaste inicialmente.
main: Es el nombre de la rama remota a la que estás enviando los cambios. En este caso, es la rama principal del repositorio.
COMO TRAER LOS CAMBIOS DEL REPOSITORIO REMOTO A LOCAL

git pull > El comando git pull se utiliza en Git para sincronizar el repositorio local con el repositorio remoto, descargando los cambios más recientes y fusionándolos automáticamente en la rama local activa.
```
COMO TRAER LO CAMBIOS DEL REPOSITORIO REMOTO Y NO FUCIONARLOS A LA RAMA LOCAL HASTA LO REVISAR Y VALIDAR SI QUIERO FUCIONAR
```
git fetch origin > El comando git fetch origin en Git se utiliza para descargar los cambios del repositorio remoto (origin) sin fusionarlos automáticamente con tu rama local. Es una operación segura que permite revisar los cambios antes de aplicarlos.
git log main..origin/main > Muestra los commits que están en origin/main (rama remota) y que no están en main (rama local)
git log: Muestra el historial de commits en un formato legible.
main: Representa tu rama local principal.
(..): El uso de dos puntos (..) en el comando tiene un propósito específico en Git:comparar dos rangos de commits.
origin/main: Representa la rama principal del repositorio remoto.
main..origin/main: Especifica el rango de commits para listar
origin/main: Commits que están en origin/main pero no en main
COMO FUCIONAR EL REPOSITORIO REMOTO CON LA RAMA LOCAL DESPUES DE HACER UN GIT FETCH ORIGIN

git merge origin/main > El comando git merge origin/main se utiliza para fusionar los cambios de la rama remota origin/main en tu rama local activa es como un git pull

git merge: Es el comando para fusionar ramas en Git. Combina los cambios de otra rama (o referencia) con la rama en la que estás trabajando actualmente.
origin/main: Especifica que deseas fusionar los cambios de la rama remota main (ubicada en el remoto origin) con tu rama local activa.
```


-> URL's productivas

```
https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository
https://docs.github.com/es/repositories/releasing-projects-on-github/managing-releases-in-a-repository
https://github.com/JAMO187/git-github/tree/main/Paquete
https://pypi.org/project/Flask-API/
https://www.npmjs.com/package/express
https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request
https://cli.github.com/manual/gh
https://cli.github.com/
https://gist.github.com/
https://docs.github.com/es/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax
https://shields.io/badges
https://www.markdownguide.org/getting-started/
https://pypi.org/
https://www.w3schools.com/python/python_ref_exceptions.asp
```



