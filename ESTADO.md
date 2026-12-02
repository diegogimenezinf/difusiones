# Difusiones Comerciales: estado del proyecto

Última actualización: 2026-12-02 (etapa 3: página publicada en GitHub Pages para el usuario de Dufour)

## Objetivo
Enviar fácilmente un mensaje a 2 difusiones comerciales de WhatsApp y a contactos puntuales,
con una lista de contactos propia como respaldo para recuperar las difusiones si fallan.

## Hechos confirmados
- Diego usa **WhatsApp Business (app)**, no la API de Meta.
- Las listas de difusión a veces se borran solas, sin causa conocida.
- Actualmente solo puede agregar contactos a las difusiones desde WhatsApp de escritorio.
- Diego prefiere responder con botones/opciones en vez de escribir.
- WhatsApp no permite que un programa externo envíe a las listas de difusión de la app.
- Diego quiere usarla desde el celular y eligió la opción "link privado" (artifact de Claude), frente a PWA instalable o API de Meta.

- **Cambio de requisitos (etapa 3)**: lo que se envía son **imágenes** (con texto opcional), a **2 difusiones y 1 contacto**.
- La herramienta **no es para Diego** sino para un usuario de Dufour, que la usará en **su propio celular**.
- Los enlaces wa.me solo llevan texto: no sirven para imágenes.
- El artifact de Claude no sirve para ese usuario (requiere cuenta de Claude y su sandbox bloquea Web Share).

## Supuestos (no confirmados)
- En el menú Compartir de WhatsApp Business se pueden elegir las difusiones como destino (hipótesis, verificar en el celular).
- El celular del usuario usa Chrome (Android) o Safari (iPhone), que soportan compartir archivos (Web Share API).
- Unos pocos cientos de contactos como máximo (envío de a uno con clic es viable).
- Teléfonos de Uruguay: se normalizan a `598` + número (099123456 → 59899123456).
- Diego abre el link con la misma cuenta de Claude en PC y celular.

## Decisiones
- **Un solo archivo fuente**: `difusiones.html`. Funciona abierto como archivo local y publicado como artifact.
- **Publicado como artifact privado**: https://claude.ai/artifact/3KYhKC48ypB5EyPTod6ydE
  (slug `12c932ad-43db-4f50-bd64-0223f07d075d`). Para republicar: `publish_files` con `as: index.html`, slug y base_version vigente.
- Capacidades declaradas en el artifact: `db` (reglas: solo el dueño lee/escribe), `user`, `downloads`.
- **Datos**: un único documento `data/users/<id>/estado` en la base del artifact (privado del usuario), que sincroniza PC y celular.
  Copia en `localStorage` como caché/respaldo local. Si la base no está disponible (archivo local), usa solo `localStorage`.
  Migración: si la base está vacía y hay datos locales, se suben automáticamente.
- Envío con enlaces `<a href="https://wa.me/<numero>?text=...">` (no `window.open`, que el sandbox del artifact bloquea).
- Descarga de respaldo vía capacidad `downloads`; si no está, `<a download>`; siempre hay "Copiar respaldo".
- Descartadas: librerías no oficiales de WhatsApp Web (riesgo de bloqueo) y API de Meta (costo, plantillas, configuración).
- Las 2 listas se llaman "Difusión 1" y "Difusión 2" (constante `LISTAS` en el script).

## Etapa 3: `web/index.html` (página independiente)
- Fuente: `difusiones/web/index.html`. Sin dependencias, pensada para hospedar en HTTPS (GitHub Pages; Web Share requiere HTTPS).
- Funciones: elegir imagen(es) + texto, botón "Compartir en WhatsApp" (Web Share API con archivos), pasos guía;
  contactos por difusión (pestañas, renombrar difusión, buscar, alta/edición/borrado);
  "Rearmar una difusión borrada" (lista con marcar agregado + progreso); respaldo JSON (se comparte o descarga) y carga JSON/CSV.
- Datos solo en `localStorage` del celular del usuario (clave `difusiones-web-v1`), con `navigator.storage.persist()`.
- Probada en Chrome headless 375px con `navigator.share` simulado: compartir con/sin imagen, alta por pestaña, renombrar,
  rearmar con progreso, persistencia tras recarga, sin desborde ni errores. Se corrigió un error de lista por defecto al cambiar de pestaña.
- **Publicada** (decisión de Diego: GitHub Pages): https://diegogimenezinf.github.io/difusiones/
  - Repo público `diegogimenezinf/difusiones` (rama `main`, raíz). Contiene `index.html` (copia de `web/index.html`), README.md y ESTADO.md.
  - Para actualizar: copiar `web/index.html` a `index.html` del repo, commit y push a `main`; Pages se republica solo.
  - Desde la sesión de Claude no se puede crear repos ni activar Pages por API: Diego lo hizo a mano.
  - Verificado 2026-12-02: la página carga en Chrome y muestra todas las secciones.
- El artifact y `difusiones.html` (etapas 1–2) quedan como están; no se usan para el usuario de Dufour.

## Completado
- Etapa 1: herramienta base (mensaje único, filtros por lista/contactos elegidos, envío con progreso, ABM de contactos, respaldo JSON/CSV).
- Etapa 2:
  - Diseño adaptado a celular (una columna, botones de 44px, sin tablas, modo oscuro).
  - Buscador de contactos.
  - Sincronización entre dispositivos vía base del artifact.
  - Botón "Enviar al siguiente: <nombre>" como enlace directo.
  - Publicación como artifact privado y declaración de capacidades.
- Verificación: prueba automática en Chrome headless a 375px de ancho con base simulada: sincroniza, abre wa.me con el texto
  correcto, marca enviado y avanza al siguiente, guarda en la base, búsqueda funciona, sin desborde horizontal, sin errores JS.
  Se corrigió un error visual ("Cancelar edición" visible cuando no debía).

## Pendiente
- Prueba real de Diego en el celular y en la PC con el link (no verificado en el entorno real de Claude ni con WhatsApp Business).
- Confirmar nombres reales de las 2 difusiones (si quiere renombrarlas).
- Cargar los contactos reales.

## Problemas conocidos / límites
- Cada envío requiere un toque y confirmar en WhatsApp (limitación de WhatsApp).
- En Android con WhatsApp normal y Business instalados, el teléfono puede preguntar con cuál abrir el enlace.
- Si Diego cargó contactos en el archivo local `difusiones.html` (versión etapa 1), esos datos no pasan solos al link:
  hay que descargar el respaldo JSON desde el archivo local y cargarlo en el link.
- Cargar un respaldo JSON reemplaza todos los datos actuales.
- Si dos dispositivos editan a la vez, gana la última escritura.

## Próximo paso
Diego le pasa el link al usuario de Dufour. Ese usuario prueba en su celular: compartir una imagen y verificar si las
2 difusiones aparecen en el menú Compartir de WhatsApp Business; cargar los contactos y guardar un respaldo.
