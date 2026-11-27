# Bitácora del laboratorio de rescate

## 1. Ver el historial

- `git log` muestra cada commit con información completa: autor, fecha, mensaje y cambios asociados.
- `git log --oneline` muestra el historial de forma resumida, con una línea por commit.
- `git log --oneline --graph --all` añade un dibujo de las ramas y muestra todas las referencias.

El código al inicio de cada commit es el hash abreviado: una identificación única del commit.

## 2. Revisar cambios antes de guardar

Después de ejecutar `git add notas.txt`, el segundo `git diff` no mostró nada porque el archivo de trabajo ya era igual a la versión que quedó en el área de preparación. `git diff --staged` muestra la diferencia entre lo preparado para el próximo commit y el último commit realizado.

## 3. Recuperar un archivo borrado

`git restore notas.txt` recupera la versión guardada de un archivo rastreado y la vuelve a poner en el directorio de trabajo. No funcionaría con un archivo que nunca se ha incluido en un commit, porque Git no tendría una versión anterior desde la cual restaurarlo.

## 4. Sacar un archivo del área de preparación

`git restore` cambia el archivo en el directorio de trabajo para volver a una versión conocida. En cambio, `git restore --staged secreto.env` solo lo retira del área de preparación; el archivo sigue existiendo en el equipo.

## 5. Corregir el mensaje del último commit

`git commit --amend -m "..."` reemplaza el último commit con uno nuevo que tiene el mensaje corregido. Se usa solo antes de hacer `push` porque cambia el historial; si ya se subió, otras personas podrían tener el commit anterior y se generarían conflictos al sincronizar.

## 6. Revertir un commit ya publicado

`git revert HEAD` no borra el commit equivocado: crea otro commit que aplica el cambio contrario. Es seguro después de hacer `push` porque conserva el historial compartido y deja clara la corrección.

## 7. Deshacer un commit local conservando los cambios

`git reset --soft HEAD~1` mueve el puntero del historial al commit anterior, pero conserva los cambios en el área de preparación. `git revert` crea un nuevo commit inverso. El reset suave sirve para corregir un commit local que aún no se ha publicado; revert sirve cuando el commit ya se compartió.

## 8. Guardar trabajo a medias

`git stash` guarda temporalmente los cambios sin commit y deja limpio el directorio de trabajo para poder cambiar de rama. `git stash pop` vuelve a aplicar esos cambios y, si todo sale bien, elimina esa copia temporal de la lista de stash.

## Historial final

```text
* ad4dd93 docs: agrega línea 5 a notas
* 90234c2 feat: agrega borrador completo
* b623b7d Revert "fix: limpia notas"
* 79ae939 fix: limpia notas
* bb2bf95 docs: agrega línea 4 a notas
* c9652ae chore: agrega .gitignore para archivos .env
* c093e6d docs: modifica línea 2 de notas
* fe8e535 feat: agrega notas y bitácora
* a633c66 chore: agrega README inicial
```
