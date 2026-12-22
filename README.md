# ponySync

Plugin de Obsidian que sincroniza tus vaults con **un servidor propio**, con cifrado de extremo a extremo: el contenido y los nombres de los archivos se cifran en el dispositivo.

> Este repositorio contiene solo el plugin compilado. **No sirve por sí solo:** necesita un servidor de ponySync y una cuenta en él. No hay un servicio público.

## Instalar

Requiere Obsidian 1.11.4 o posterior.

1. En Obsidian, abre **Ajustes → Plugins de comunidad → Explorar**, instala **BRAT** y actívalo.
2. En los ajustes de BRAT, toca **Add beta plugin** y pega: `stevensonramirez/ponySync-plugin`
3. Activa **ponySync** en **Plugins de comunidad**.
4. En los ajustes de ponySync, toca **Conectar vault** y escribe la dirección de tu servidor, tu cuenta y la contraseña de cifrado del vault.

Desde la 0.4.4, ponySync se actualiza solo: comprueba la firma de cada versión antes de instalarla. Se puede apagar en sus ajustes. BRAT solo hace falta para la primera instalación.

**Sin BRAT:** descarga `main.js`, `manifest.json` y `styles.css` de la [última versión](../../releases/latest) en `<vault>/.obsidian/plugins/ponysync/` y reinicia Obsidian.

## Antes de conectar

- Apaga Obsidian Sync u otro sincronizador en ese vault. Dos a la vez pueden duplicar o dañar archivos.
- Haz una copia del vault. Sincronizar no es respaldar.
- Guarda la contraseña de cifrado: si se pierde, el servidor no puede recuperarla.
