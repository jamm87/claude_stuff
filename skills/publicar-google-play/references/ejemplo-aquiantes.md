# Publicar una app en Google Play: preguntas y respuestas

23 dic 2026 · @Jorge

Todas las preguntas que Google Play Console plantea al publicar una app, con las respuestas dadas para «¿Aquí qué había antes?» (paquete app.aquiantes, cuenta Maliciosa Devs). Sirve de plantilla: llega a la consola con las respuestas ya decididas.

## Datos que hay que traer decididos

Si llegas a Play Console con esto escrito, la configuración entera se hace del tirón.

| Dato | Límite | Valor en ¿Aquí qué había antes? |
| --- | --- | --- |
| Nombre de la app | 30 caracteres | ¿Aquí qué había antes? (22) |
| Nombre del paquete | no se puede cambiar nunca | app.aquiantes |
| Idioma predeterminado | — | Español (España) – es-ES |
| Aplicación o juego | — | Aplicación |
| Gratis o de pago | de gratis a pago es irreversible tras publicar | Sin coste |
| Categoría | — | Mapas y navegación |
| Descripción breve | 80 caracteres | 77 caracteres |
| Descripción completa | 4000 caracteres | 605 caracteres |
| Correo de contacto público | — | contacto@maliciosa.dev |
| Web | — | https://aqui-antes.app |
| Política de privacidad | URL pública, HTTPS, no PDF, sin login | https://aqui-antes.app/privacidad/ |
| Términos del servicio | opcional | https://aqui-antes.app/terminos/ |
| Icono | PNG/JPEG, 512×512, máx. 1 MB | icono-512.png |
| Gráfico de funciones | PNG/JPEG, 1024×500, máx. 15 MB | imagen-destacada-1024x500.png |
| Capturas de teléfono | 2 a 8, 16:9 o 9:16, lado 320–3840 px, máx. 8 MB | 5 capturas de 1080×1920 |

Para que la app pueda promocionarse, Google pide al menos 4 capturas de 1080×1080 px como mínimo.

## Antes de crear la app: la cuenta

Se hace una sola vez por cuenta, no por app. Todo esto lo tiene que hacer una persona: implica identidad, pago y datos fiscales.

- Cuota de alta de 25 USD, pago único.
- Verificación del correo y del teléfono de contacto.
- Nombre legal y dirección.
- **Estado de comerciante**: obligatorio declararlo antes de febrero de 2027; si no, el perfil y las apps se retiran de Google Play en todo el mundo.
- Verificación de desarrolladores de Android (documento de identidad).
- Nombre público de desarrollador y correo público de desarrollador, que se verifica aparte del de contacto.

## Crear la aplicación

Formulario corto: nombre, paquete (con botón «Comprobar disponibilidad»), idioma predeterminado, aplicación o juego, gratis o de pago.

La pantalla trae activada por defecto la **protección automática**: añade una comprobación de instalador al código, de modo que quien instale el APK desde fuera de Play reciba un aviso para descargarlo de Play. Se puede desactivar ahí mismo. Déjala activada si solo distribuyes por Play; desactívala si vas a repartir el APK por tu cuenta.

Al final hay **tres casillas legales**, que firma la persona, no el agente:

1. La aplicación cumple las Políticas del Programa para Desarrolladores.
2. Aceptar los Términos del Servicio de la Firma de Aplicaciones de Play. Es la que habilita subir AAB y la que genera luego las huellas SHA-256.
3. Aceptar las leyes de exportación de EE. UU., incluidos los requisitos sobre software con funciones de encriptación.

## Contenido de la aplicación: las 12 declaraciones

Son 12 tareas en Política y programas → Contenido de la aplicación. Guardarlas no envía nada a revisión: deja los cambios en Resumen de publicación.

| Declaración | Pregunta | Respuesta dada |
| --- | --- | --- |
| Política de privacidad | URL de la política de privacidad | https://aqui-antes.app/privacidad/ |
| Datos de inicio de sesión | ¿Alguna parte de tu aplicación está restringida? | No |
| Anuncios | ¿Tu aplicación contiene anuncios? | No |
| Clasificación de contenido | cuestionario IARC (sección aparte) | PEGI 3 |
| Contenido y audiencia objetivo | ¿Cuáles son los grupos de edad objetivos? | 13-15, 16-17, a partir de 18 |
| Seguridad de los datos | ¿Recoge o comparte datos de usuario de alguno de los tipos requeridos? | No |
| ID de publicidad | ¿Tu aplicación usa un ID de publicidad? | No |
| Aplicaciones gubernamentales | ¿Desarrollada por o en nombre de una entidad gubernamental? | No |
| Funciones financieras | selecciona todas las funciones financieras que ofrece | Mi aplicación no proporciona funciones financieras |
| Aplicaciones de salud | selecciona todas las funciones de salud | Mi aplicación no tiene ninguna función de salud |
| Estado de comerciante (app) | ¿Tu estado de comerciante se aplica a esta aplicación? | Sí |
| Categoría y contacto | categoría y datos de contacto de la ficha | Mapas y navegación |

### Detalles que conviene recordar

- **Audiencia objetivo**: si la clasificación ESRB ya es para mayores de 13, Play no deja marcar franjas infantiles, y al no marcarlas el formulario salta directo al resumen sin preguntar si la app se dirige a niños.
- **ID de publicidad**: responder que sí hace que Google bloquee las versiones que no incluyan el permiso `com.google.android.gms.permission.AD_ID`. Se declara según lo que la app hace hoy y se cambia el día que se añada AdMob, antes de subir esa versión. Ojo: Firebase Analytics y Crashlytics declaran ese permiso por su cuenta y se fusiona con el manifiesto.
- **Seguridad de los datos**: Google define recoger como transferir datos fuera del dispositivo, y compartir como transferirlos a un tercero. Los datos enviados solo para procesarlos en el momento, de forma efímera y sin guardarlos, no cuentan como recogida. Por eso el GPS que solo centra el mapa, las teselas pedidas al IGN y el texto enviado a Nominatim se declararon como “no se recoge”.
- **Estado de comerciante a nivel de app**: viene preseleccionado a Sí si la cuenta se declaró comerciante. Responder No informa a los usuarios del EEE y Reino Unido de que las leyes de protección del consumidor no se aplican a esa app.
- Añadir anuncios más adelante no obliga a crear otra app, pero sí a rehacer tres cosas: la declaración de Anuncios, la de Seguridad de los datos y el cuestionario de clasificación.

## Clasificación de contenido (cuestionario IARC)

Tres pasos: categoría, cuestionario y resumen. Al completarlo se aceptan los Términos de Uso de la IARC, que es una aceptación legal de un tercero. Google y la IARC comparten los datos de contacto y las respuestas con las autoridades de clasificación.

En el paso 1 se pide un correo de contacto y la categoría: Juego, Social o comunicación, o Todos los demás tipos de aplicaciones.

| Pregunta | Respuesta |
| --- | --- |
| ¿Contiene contenido sujeto a clasificación que se descarga como parte del paquete? | No |
| ¿Permite de forma nativa que los usuarios interactúen o intercambien contenido entre ellos? | No |
| ¿Incluye o promociona contenido que no forma parte de la descarga inicial? | Sí |
| ¿Puede contener material violento? | No |
| ¿Puede contener material sexual o desnudos? | No |
| ¿Puede contener lenguaje potencialmente ofensivo? | No |
| ¿Puede contener referencias a drogas ilegales o recreativas? | No |
| ¿Hace hincapié en la promoción o venta de productos con restricción de edad? | No |
| ¿Comparte la ubicación física y precisa del usuario con otros usuarios? | No |
| ¿Permite a los usuarios comprar contenido digital? | No |
| ¿Incluye recompensas en metálico, tarjetas regalo o NFT? | No |
| ¿Es un navegador web o un motor de búsqueda? | No |
| ¿Es principalmente informativa o educativa? | Sí |

Las dos respuestas afirmativas fueron criterio propio: la app descarga ortofotos del IGN y teselas de OpenStreetMap, que no viajan en el APK, y muestra fotografía aérea oficial con fin informativo. El GPS centra el mapa y lo que se comparte es un punto, no la posición del usuario dentro de la app.

Clasificaciones resultantes: ClassInd **L**, ESRB **Para todos**, PEGI **3**, USK **0** (descriptor: contenidos para diferentes grupos de edad), IARC Generic **3+**.

El botón Siguiente del cuestionario queda inhabilitado hasta pulsar Guardar, aunque todas las secciones aparezcan como completadas.

## Ficha de Play Store y configuración de la tienda

La ficha está en Aumentar usuarios → Fichas de Play Store → Crear ficha de Play Store predeterminada. La categoría y el contacto están en otro sitio: Configuración de la tienda.

En el paso de reseña de la ficha hay una **Declaración de recursos de IA**: no etiquetar recursos, o etiquetar recursos como creados o editados con IA. Va sobre las imágenes de la ficha, no sobre cómo se escribió el código de la app.

### Qué se rellenó

- Nombre, descripción breve y descripción completa.
- Icono, gráfico de funciones y 5 capturas de teléfono.
- Declaración de recursos de IA: no etiquetar recursos.
- Categoría: Mapas y navegación.
- Datos de contacto de la ficha: correo contacto@maliciosa.dev y web https://aqui-antes.app. El teléfono se dejó vacío; es opcional y se muestra en público.

### Detalles de la interfaz que cuesta descubrir

- Cada hueco de imagen abre su propia biblioteca de recursos y filtra por el tamaño que acepta: un archivo subido desde el hueco del icono no aparece disponible para el gráfico de funciones. Hay que subir cada recurso desde su propio hueco.
- El orden de las capturas es el de subida y se reordena arrastrando.
- Las descripciones admiten saltos de línea y viñetas escritas a mano, y enlaces en texto plano.

## Pruebas y publicación

Para una cuenta personal nueva, Google exige pasar por una prueba cerrada antes de poder pedir acceso a producción. Los tres requisitos que marca el panel:

1. Publicar una versión de prueba cerrada.
2. Tener al menos **12 testers** que hayan aceptado participar.
3. Ejecutar la prueba con esos 12 testers como mínimo durante al menos **14 días seguidos**.

Al enviar la solicitud de acceso a producción hay que responder además algunas preguntas sobre cómo se reclutó a los testers y qué se aprendió.

La prueba interna es opcional y no cuenta para ese requisito, pero sirve para repartir compilaciones en segundos a un grupo pequeño.

Las huellas SHA-256 de la clave de firma y de la clave de subida aparecen en Firma de aplicaciones de Play, y solo después de subir el primer AAB.

## Reparto de tareas

**Lo hace Claude en la consola**: crear la app, rellenar los formularios de declaraciones, el cuestionario de clasificación, los textos de la ficha, la categoría, los datos de contacto y subir los recursos gráficos que le pases adjuntos en el chat.

**Lo hace Jorge**: inicio de sesión, contraseñas y códigos; el pago de los 25 USD; documentos de identidad, tarjeta, dirección y teléfono; aceptar condiciones y declaraciones legales (las tres casillas al crear la app, los Términos de Uso de la IARC, el estado de comerciante); subir el AAB; invitar probadores; enviar a revisión y publicar.

**Decisiones que conviene traer tomadas**, porque ninguna se puede deducir del código:

- Si la app usa algún SDK con ID de publicidad.
- Si el estado de comerciante se aplica a esa app concreta.
- Cómo se hicieron el icono y el gráfico de funciones, para la declaración de recursos de IA.
- Qué datos salen del dispositivo y si se guardan, para Seguridad de los datos.
