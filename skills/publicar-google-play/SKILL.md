---
name: publicar-google-play
description: Guía para publicar una app Android en Google Play Console con la cuenta Maliciosa Devs. Cubre los datos que hay que traer decididos, la creación de la app, las 12 declaraciones de Contenido de la aplicación, el cuestionario IARC, la ficha de Play Store, la prueba cerrada y el reparto de tareas entre Claude y Jorge. Úsala siempre que se hable de publicar, subir o preparar una app en Google Play, en Play Console o en la Play Store, de su ficha o de sus declaraciones (seguridad de los datos, ID de publicidad, clasificación de contenido), aunque no se nombre la skill.
---

# Publicar una app en Google Play

El objetivo es llegar a Play Console con todas las respuestas decididas, para que la configuración se haga de una sola vez.

`references/ejemplo-aquiantes.md` es un **ejemplo ya resuelto** (app «¿Aquí qué había antes?», paquete `app.aquiantes`). Léelo para ver el formato y el nivel de detalle. **Sus respuestas no valen para otras apps**: no las copies. Cada app nueva se responde desde cero, preguntando a Jorge o leyendo el código.

## Reglas

- Si falta un dato, deja el hueco a la vista o pregunta. No lo rellenes con algo verosímil.
- Marca como **propuesta** todo lo que deduzcas tú (por ejemplo, leyendo el código), y sepáralo de lo que Jorge haya confirmado.
- Lo legal, la identidad, los pagos y los envíos los hace Jorge, nunca Claude (ver «Reparto de tareas»).

## Paso 0: comprobar lo que caduca

Estos datos eran ciertos en diciembre de 2026. Si ha pasado tiempo, avisa de que conviene comprobarlos en la consola:
- Estado de comerciante a nivel de cuenta: obligatorio antes de febrero de 2027.
- Cuenta personal nueva: prueba cerrada con al menos 12 testers durante 14 días seguidos antes de pedir acceso a producción.
- Límites de texto e imágenes de la tabla del paso 1.

## Paso 1: decisiones previas (preguntar antes de abrir la consola)

Las siguientes no se pueden deducir del código; pregúntalas siempre:
1. ¿Usa algún SDK que declare ID de publicidad? (AdMob, Firebase Analytics o Crashlytics añaden `com.google.android.gms.permission.AD_ID` al manifiesto.)
2. ¿Se aplica el estado de comerciante a esta app?
3. ¿Cómo se hicieron el icono y el gráfico de funciones? (para la declaración de recursos de IA)
4. ¿Qué datos salen del dispositivo, a quién van y si se guardan? (para Seguridad de los datos)

Después reúne esta tabla para la app nueva y enséñasela a Jorge con los huecos marcados:

| Dato | Límite |
| --- | --- |
| Nombre de la app | 30 caracteres |
| Nombre del paquete | no se puede cambiar nunca |
| Idioma predeterminado | — |
| Aplicación o juego | — |
| Gratis o de pago | pasar de gratis a pago es irreversible tras publicar |
| Categoría | — |
| Descripción breve | 80 caracteres |
| Descripción completa | 4000 caracteres |
| Correo de contacto público | — |
| Web | — |
| Política de privacidad | URL pública, HTTPS, no PDF, sin login |
| Términos del servicio | opcional |
| Icono | PNG/JPEG, 512×512, máx. 1 MB |
| Gráfico de funciones | PNG/JPEG, 1024×500, máx. 15 MB |
| Capturas de teléfono | de 2 a 8, 16:9 o 9:16, lado de 320 a 3840 px, máx. 8 MB (para que la app pueda promocionarse: al menos 4 de 1080×1080 px o más) |

Cuenta los caracteres de los textos y dilo junto a cada uno.

## Paso 2: crear la app

Formulario: nombre, paquete («Comprobar disponibilidad»), idioma, aplicación o juego, gratis o de pago.
- **Protección automática** (viene activada): déjala activada si la app solo se distribuye por Play; desactívala si el APK se va a repartir por fuera.
- Las **tres casillas legales** (políticas, Términos de la Firma de Aplicaciones de Play y leyes de exportación de EE. UU.) las marca Jorge.

## Paso 3: las 12 declaraciones (Política y programas → Contenido de la aplicación)

Política de privacidad · Datos de inicio de sesión · Anuncios · Clasificación de contenido · Contenido y audiencia objetivo · Seguridad de los datos · ID de publicidad · Aplicaciones gubernamentales · Funciones financieras · Aplicaciones de salud · Estado de comerciante (app) · Categoría y contacto.

Guardarlas no envía nada a revisión. Criterios:
- **Seguridad de los datos**: «recoger» es transferir datos fuera del dispositivo y «compartir» es transferirlos a un tercero. Lo que se envía solo para procesarlo al momento, de forma efímera y sin guardarlo, no cuenta como recogida.
- **ID de publicidad**: responde según lo que la app hace hoy. Si se responde Sí, Play bloquea las versiones que no lleven el permiso AD_ID.
- **Audiencia objetivo**: si la clasificación ya es para mayores de 13, Play no deja marcar franjas infantiles.
- **Estado de comerciante (app)**: responder No informa a los usuarios del EEE y el Reino Unido de que no se aplican las leyes de protección del consumidor.
- Añadir anuncios más adelante obliga a rehacer tres cosas: Anuncios, Seguridad de los datos y la clasificación IARC.

## Paso 4: cuestionario IARC

Tres pasos: categoría (Juego / Social o comunicación / Todos los demás tipos), cuestionario y resumen. Explica a Jorge cada respuesta afirmativa. Los Términos de Uso de la IARC los acepta Jorge. El botón Siguiente no se habilita hasta pulsar **Guardar**.

## Paso 5: ficha de Play Store y configuración de la tienda

- Ficha: Aumentar usuarios → Fichas de Play Store → Crear ficha de Play Store predeterminada. La categoría y el contacto están aparte, en Configuración de la tienda.
- Declaración de recursos de IA: va sobre las imágenes de la ficha, no sobre el código.
- Cada hueco de imagen tiene su propia biblioteca filtrada por tamaño, así que hay que subir cada recurso desde su hueco. Las capturas se ordenan por orden de subida y se reordenan arrastrando.
- Las descripciones admiten saltos de línea, viñetas escritas a mano y enlaces en texto plano.
- El teléfono de contacto es opcional y se muestra en público.

## Paso 6: pruebas y publicación

- Cuenta personal nueva: prueba cerrada con 12 testers o más durante 14 días seguidos, y luego unas preguntas al pedir acceso a producción (cómo se reclutó a los testers y qué se aprendió).
- La prueba interna es opcional y no cuenta para el requisito, pero sirve para repartir compilaciones rápido.
- Las huellas SHA-256 aparecen en Firma de aplicaciones de Play después de subir el primer AAB.

## Reparto de tareas

**Claude**: crear la app, rellenar las declaraciones, el cuestionario IARC, los textos de la ficha, la categoría y el contacto, y subir los recursos gráficos que Jorge pase en el chat.

**Jorge**: inicio de sesión, contraseñas y códigos; pago de la cuota; documentos de identidad, tarjeta, dirección y teléfono; aceptar condiciones y declaraciones legales (las tres casillas, los Términos de la IARC, el estado de comerciante); subir el AAB; invitar a los testers; enviar a revisión y publicar.

La cuenta de desarrollador (Maliciosa Devs) ya está dada de alta: la cuota, las verificaciones y el estado de comerciante se hacen una vez por cuenta, no por app.

## Resultado

Al terminar, deja un documento con el mismo formato que el ejemplo, con las respuestas dadas para esa app, para que sirva de registro.
