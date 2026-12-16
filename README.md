# Dictado v2.0

Habla y la IA lo ordena. Dicta es una app de dictado por voz: tú hablas con naturalidad y Claude quita las muletillas, aplica tus correcciones y te devuelve el texto limpio y organizado, listo para pegar donde lo necesites.

**Úsala aquí: https://dicta-voz.vercel.app**

Funciona en computadora, tablet y teléfono. No hay que descargar nada.

## Qué necesitas

- Chrome, Edge o Safari.
- Un micrófono.
- Tu propia clave de API de Claude (se paga por uso; con unos pocos dólares alcanza para muchísimos dictados).

## Cómo empezar

1. Abre https://dicta-voz.vercel.app
2. Ve a **Ajustes** y abre **«¿Cómo consigo mi clave?»**. Sigue los pasos para crear tu clave en console.anthropic.com y ponle un límite de gasto mensual.
3. Pega tu clave en **Ajustes**.
4. Vuelve a **Dictar**. Bajo el micrófono, la lista **Micrófono** muestra los dispositivos de tu equipo (por defecto, el predeterminado del sistema); elige el que quieras. En Chrome o Edge 135 o superior.
5. Toca el micrófono y habla. Al parar, el texto ordenado aparece a la derecha y queda copiado.

## Instalarla como app

- **Computadora (Chrome o Edge):** abre el enlace y pulsa el icono de instalar que aparece en la barra de direcciones (o menú ⋮ → «Instalar Dictado v2.0»).
- **Android:** abre el enlace en Chrome → menú ⋮ → «Instalar app» o «Añadir a pantalla de inicio».
- **iPad / iPhone:** abre el enlace en Safari → botón Compartir → «Añadir a pantalla de inicio». Si el micrófono no responde en la app instalada, úsala directamente desde Safari.

## Modos

| Modo | Para qué sirve |
| --- | --- |
| Organizado | Reordena las ideas en párrafos y listas claras |
| Solo limpiar | Quita muletillas y pone puntuación, sin cambiar tus palabras |
| Mensaje | Texto breve y natural para chat |
| Correo | Saludo, cuerpo ordenado y despedida |
| Notas | Título y viñetas, con pendientes al final |
| Prompt para IA | Convierte tu idea en una instrucción clara para un asistente |

## Tu clave y tu privacidad

- Tu clave se guarda **solo en tu dispositivo** y se envía únicamente a Anthropic (api.anthropic.com). Esta app no tiene servidor propio: nadie más la ve.
- Es personal: no la compartas ni la pegues en chats.
- En un equipo compartido, bórrala al terminar con el botón **«Borrar mi clave de este dispositivo»** en Ajustes.
- El historial de dictados también se guarda solo en tu dispositivo.
- El reconocimiento de voz lo hace tu navegador, que puede enviar el audio a su proveedor (Google, Microsoft o Apple) para transcribirlo.

## Creado por Datly Educación

Dicta nació en [datlyeducacion.com](https://datlyeducacion.com), una escuela para aprender Excel, Power BI e inteligencia artificial aplicados al día a día real, tanto a nivel personal y familiar como corporativo.

Si quieres aprender mucho más:

- Visita nuestro sitio web: [datlyeducacion.com](https://datlyeducacion.com)
- Síguenos en Instagram: [@datlyeducacion](https://www.instagram.com/datlyeducacion/)
- Síguenos en LinkedIn: [Datly Educación](https://www.linkedin.com/company/datly-educaci%C3%B3n/)

## Tener tu propia copia (opcional)

Dicta es una web estática: no hay nada que compilar.

1. Haz un *fork* de este repositorio (botón **Fork** arriba a la derecha).
2. Impórtalo en [Vercel](https://vercel.com/new), [Netlify](https://app.netlify.com) o actívale GitHub Pages. En Vercel, deja *Framework Preset* en **Other**.
3. Para probarla en tu computadora: `python -m http.server 5173` dentro de la carpeta y abre `http://localhost:5173`.

## Licencia

Código libre bajo licencia [MIT](LICENSE): puedes usarlo, modificarlo y compartirlo, conservando el aviso de autoría de Datly Educación.
