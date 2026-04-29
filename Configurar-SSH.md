# Guía de Configuración: Conexión Segura vía SSH

Para trabajar con GitHub desde la terminal de forma profesional y evitar que se te pida la contraseña en cada envío (`push`), utilizaremos llaves **SSH**. Este método es más seguro y eficiente que el uso de HTTPS.

---

## Paso 1: Revisar llaves existentes

Antes de crear una llave nueva, debemos verificar si ya tienes una configurada en tu equipo. Abre la terminal y ejecuta:

```bash
ls -al ~/.ssh
```

**¿Qué buscar?**
Debes revisar si en la lista aparecen archivos con nombres como `id_ed25519.pub` o `id_rsa.pub`. 

> 💡 **Nota importante:** Si ves el archivo **`id_ed25519.pub`**, significa que ya tienes una llave creada. **Puedes saltar directamente al Paso 3.**

---

## Paso 2: Generar una nueva llave SSH

Si no tienes ninguna llave o quieres crear una específica para la universidad, ejecuta el siguiente comando reemplazando el texto entre comillas con tu **correo institucional**:

```bash
ssh-keygen -t ed25519 -C "tu-correo@ufromail.cl"
```

1.  Cuando te pida "Enter file in which to save the key", presiona **Enter** para usar la ruta por defecto.
2.  Cuando te pida una "passphrase", puedes presionar **Enter** dos veces para dejarla en blanco (esto facilita el uso rápido en laboratorios).

---

## Paso 3: Obtener el contenido de tu llave pública

Ahora necesitamos copiar el "código" de tu llave para entregárselo a GitHub. Ejecuta:

```bash
cat ~/.ssh/id_ed25519.pub
```

Aparecerá una línea de texto larga que comienza con `ssh-ed25519...`. **Selecciona todo ese texto y kópialo.**

---

## Paso 4: Vincular la llave con GitHub

1.  Inicia sesión en tu cuenta de **GitHub**.
2.  Haz clic en tu foto de perfil (esquina superior derecha) y selecciona **Settings**.
<img width="340" height="346" alt="settings" src="https://github.com/user-attachments/assets/23285f9d-0205-456b-9ce1-939a4920f4ea" />

3.  En el menú lateral izquierdo, busca la sección **SSH and GPG keys**.
<img width="344" height="372" alt="ssh keys" src="https://github.com/user-attachments/assets/e02f3892-52da-4cbf-bf3d-6fe041262d75" />

4.  Haz clic en el botón verde que dice **New SSH key**.
<img width="994" height="219" alt="new ssh key" src="https://github.com/user-attachments/assets/c65e8fa2-d678-4f4a-8271-f259b29b6ea7" />

5.  Completa los campos de la siguiente manera:
    * **Title:** Elige un nombre que identifique tu computador (ej: `[Laptop-Personal-Juan]` o `[PC-Laboratorio-UFRO]`).
    * **Key type:** Déjalo como "Authentication Key".
    * **Key:** Pega aquí todo el contenido que copiaste en el **Paso 3**.
<img width="1022" height="606" alt="sshe key generate" src="https://github.com/user-attachments/assets/6b2d6171-5cb6-4d72-b07d-0c3ce5c16e88" />

6.  Haz clic en **Add SSH key**. Es posible que GitHub te pida confirmar tu contraseña.

---

## Paso 5: Prueba de conexión

Para verificar que todo quedó bien configurado, ejecuta en tu terminal:

```bash
ssh -T git@github.com
```

Si es la primera vez, te preguntará si confías en la conexión. Escribe `yes` y presiona **Enter**. Si ves un mensaje como:
> *"Hi [tu-usuario]! You've successfully authenticated..."*

**¡Felicidades! Tu conexión segura está lista.** Ahora ya no necesitarás ingresar contraseñas al realizar tus desafíos prácticos.

---

### 🚨 ¿Problemas comunes?
* **Permiso denegado:** Asegúrate de haber copiado la llave completa, incluyendo el correo al final.
* **Comando cat falla:** Verifica que el nombre del archivo sea exactamente el que se generó en el paso 2 (usualmente `id_ed25519.pub`).