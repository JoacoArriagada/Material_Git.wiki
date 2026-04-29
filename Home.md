# Diccionario Git de Supervivencia

Esta guía contiene los **20 comandos esenciales** que todo estudiante de Ingeniería Civil Informática debe conocer. Están organizados de forma lógica según el flujo de trabajo real en un proyecto.

---

## I. Configuración Inicial

Antes de empezar, Git debe saber quién eres para "firmar" tus aportes.

### `git config --global user.name "[nombre]"`
> **¿Para qué sirve?**: Para que Git sepa quién eres. Es como ponerle tu firma a cada cambio que hagas. 
> 💡 *Nota: Si estás utilizando un notebook de la universidad, puedes saltarte este paso si ya está configurado.*

### `git remote -v`
> **¿Para qué sirve?**: Para ver a qué repositorio en internet (GitHub, GitLab) está conectado tu computador. Es vital para confirmar que estás enviando tu código al lugar correcto y no a otro lado.

---

## II. Crear o Traer Proyectos

### `git init`
> **¿Para qué sirve?**: Convierte una carpeta normal en un "repositorio de Git". Es el punto de partida absoluto de cualquier proyecto nuevo que empieces desde cero.

### `git clone [url]`
> **¿Para qué sirve?**: Para sacarle una copia a un proyecto que ya existe en internet y traerlo a tu computador. Es lo primero que harás cuando te unas a un grupo de trabajo.

---

## III. El Ciclo Diario: Guardar cambios

Este es el flujo que repetirás cientos de veces al día.

### `git status`
> **¿Para qué sirve?**: **Tu mejor amigo.** Te dice qué archivos has modificado, qué vas a guardar y si tienes errores pendientes. Úsalo antes de cualquier otro comando.

### `git add . / git add [archivo]`
> **¿Para qué sirve?**: Es como meter los archivos en una caja antes de cerrarla. Le dices a Git: *"estos son los cambios específicos que quiero que prepares para guardar"*.

### Ojo con este dato : al utilizar "git add ." estás añadiendo todos los archivos moficados

### `git commit -m "[mensaje]"`
> **¿Para qué sirve?**: Es cerrar la caja y ponerle una etiqueta. El mensaje debe ser claro y explicar qué hiciste (ej: `git commit -m "Solución al error de login"`).

### `git log`
> **¿Para qué sirve?**: Es el historial o "diario de vida" del proyecto. Muestra la lista de todos los commits realizados, quién los hizo y cuándo.

### `git diff`
> **¿Para qué sirve?**: Te muestra línea por línea qué cambiaste exactamente comparado con la última versión guardada. Útil para revisar tu código antes de hacer un commit.

---

## IV. Ramas: Trabajar en equipo 

Las ramas te permiten experimentar sin romper la versión principal del software.

### `git branch`
> **¿Para qué sirve?**: Te muestra en qué "línea de tiempo" o rama estás trabajando actualmente. La rama principal siempre se llama `main` o `master`.

### `git checkout [rama]` / `git switch [rama]`
> **¿Para qué sirve?**: Sirven para saltar de una rama a otra. Es como viajar entre dimensiones del proyecto: puedes trabajar en una función nueva en una rama y volver a la versión estable en un segundo.

### `git merge [rama]`
> **¿Para qué sirve?**: Para unir dos ramas. Si terminaste una tarea en tu rama personal, usas este comando para fusionar ese trabajo con la rama del grupo (`develop`).

---

## V. Sincronizar con la Nube (GitHub)

### `git push`
> **¿Para qué sirve?**: Empujar tus cambios guardados desde tu computador hacia los servidores de GitHub. Solo después de este comando tus compañeros podrán ver tu trabajo.

### `git pull`
> **¿Para qué sirve?**: Bajar los cambios que otros hicieron en GitHub hacia tu computador. **Regla de oro:** haz un `pull` siempre antes de empezar a trabajar para evitar conflictos.

### `git fetch`
> **¿Para qué sirve?**: Es como asomarse a ver si hay cambios nuevos en internet, pero sin bajarlos todavía. Solo sirve para "revisar" qué hay de nuevo.

---

## VI. El Maletín de Emergencias (Si algo sale mal)

### `git stash`
> **¿Para qué sirve?**: Es un "bolsillo temporal". Si tienes cambios a medias pero tienes que cambiar de rama urgente, los guardas aquí para que no se pierdan ni estorben.

### `git stash pop`
> **¿Para qué sirve?**: Saca lo que guardaste en el "bolsillo" y lo vuelve a poner en tu código para que sigas donde te quedaste.

### `git reset [archivo]`
> **¿Para qué sirve?**: Si te arrepentiste de haber preparado un archivo con `git add`, esto lo saca de la "caja" para que no se guarde en el próximo commit.

### `git revert [commit]`
> **¿Para qué sirve?**: **El botón de pánico oficial.** Si cometiste un error grave en el pasado, esto crea un nuevo cambio que deshace ese error de forma segura, manteniendo el historial limpio.

---

> 💡 **Tip para tu estudio:** No intentes memorizar todo el primer día. Ten esta Wiki abierta durante tus laboratorios y úsala como referencia hasta que tus dedos se aprendan los comandos solos.