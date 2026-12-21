# Estado del proyecto — Soluciones IAmax
_Última actualización: 2026-12-21 · Repositorio: `SolucionesIAmaX/solucionesiamax-app`, rama `main`_

Este documento está escrito para que **cualquier persona o cualquier otra IA** pueda leerlo y continuar exactamente donde quedamos, sin necesitar explicaciones adicionales. Si eres una IA leyendo esto por primera vez: lee todo el documento antes de tocar código.

---

## 1. Qué es el proyecto (en una frase)

Una plataforma donde un barbero se registra solo (sin que nadie lo ayude manualmente), crea su barbería en 4 pasos, y obtiene un link público para que sus clientes reserven citas. Soluciones IAmax es la empresa dueña de la plataforma, y cobra a cada barbero por usarla.

---

## 2. Las piezas del sistema (el "mapa")

| Pieza | Para qué sirve | Dónde vive |
|---|---|---|
| **`index.html`** | Todo el frontend: registro, login, panel del barbero, panel del administrador, y la página pública de reservas. Es **un solo archivo** con un router interno que decide qué mostrar según la URL. | Repositorio GitHub `SolucionesIAmaX/solucionesiamax-app`, archivo en la raíz |
| **GitHub** | Guarda el código. Cada cambio se sube aquí primero. | `github.com/SolucionesIAmaX/solucionesiamax-app`, rama `main` |
| **Netlify** | Toma lo que hay en GitHub y lo publica como página web real. Se actualiza solo con cada cambio en GitHub (si no está pausado, ver sección 7). | `solucionesiamax-app.netlify.app` |
| **Supabase** | La base de datos (Postgres) + el sistema de login (Supabase Auth). Proyecto `wfgktdfvizioozzjubtm`. | `supabase.com`, proyecto `wfgktdfvizioozzjubtm` |

**Flujo de una petición:** el navegador pide `solucionesiamax-app.netlify.app/algo` → Netlify sirve `index.html` → un script de ese archivo mira la URL (`algo`) y decide: ¿es el registro? ¿es `/admin`? ¿es la página pública de una barbería? → el resto del `index.html` habla directamente con Supabase (base de datos y login) usando una llave pública (`anon key`) que está escrita en el propio archivo.

---

## 3. Las 3 "caras" de `index.html` (muy importante entenderlo)

El router (un script muy pequeño al principio del archivo) decide cuál de estas tres secciones mostrar, mirando la URL:

1. **`/` , `/registro` o `/index.html`** → muestra el **registro** (`#app-onboarding`). Esta sección también contiene, dentro de sí misma: una pantalla de bienvenida (elegir "Crear mi barbería" o "Iniciar sesión"), el login normal, los 4 pasos del registro, la pantalla de éxito, el panel del barbero (editar logo, foto, servicios, horarios, datos del negocio), y la pantalla de "nueva contraseña" (para cuando alguien usa el link de recuperación de correo).
2. **`/admin`** → muestra el **panel maestro de Soluciones** (`#app-admin`). Aquí es donde Soluciones ve **todas** las barberías creadas por cualquier persona, y puede apagar, encender o eliminar cualquiera. Solo entra quien tenga la cuenta marcada como administrador (ver sección 5).
3. **Cualquier otra cosa (`/nombre-de-la-barberia`)** → muestra la **página pública de reservas** (`#app-barberia`) de esa barbería específica, donde el cliente elige servicio, fecha y hora, y confirma su cita.

Cada una de estas tres secciones tiene su **propio bloque `<script>`** independiente, con su propia conexión a Supabase. Si editas uno, los otros no se tocan solos.

---

## 4. Las 9 tablas de la base de datos (Supabase, proyecto `wfgktdfvizioozzjubtm`)

| Tabla | Qué guarda |
|---|---|
| `businesses` | Cada barbería: nombre, slug (para la URL), logo, WhatsApp, si está activa, a quién pertenece (`owner_user_id`), fecha de próximo pago (`next_payment_due`) |
| `staff` | Los barberos de cada negocio (nombre, foto, WhatsApp) |
| `services` | Los servicios que ofrece cada barbería (nombre, duración, precio) |
| `business_hours` | Horario de atención por día de la semana |
| `blocked_slots` | Bloqueos recurrentes (ej. hora de almuerzo, todos los días) |
| `special_dates` | Bloqueos de una fecha específica (ej. "Carlos Franco, 6 de diciembre, 2pm-3pm") |
| `appointments` | Las citas reservadas por los clientes (nombre, teléfono, servicio, fecha, hora) |
| `staff_access` | Códigos de acceso internos de cada barbero (sensible, nunca público) |
| `staff_schedules` | Horarios individuales por barbero (si un negocio tiene más de uno) |

**Regla de seguridad (RLS) general:** cualquiera puede **leer** la info del "menú" de una barbería (nombre, servicios, horarios) porque eso es lo que necesita la página pública para funcionar. Pero **solo el dueño autenticado de esa barbería específica** puede **escribir/editar/borrar** sus propios datos. Los datos de clientes (`appointments` con nombre/teléfono) y los códigos de staff **no son de lectura pública en ningún caso** — esto se corrigió porque originalmente todo estaba abierto a cualquiera con la llave pública.

---

## 5. Cómo funciona el acceso (login) — tres niveles distintos

Esto es lo más importante de entender antes de tocar nada relacionado con cuentas:

1. **Un barbero cualquiera** se registra con correo+contraseña → Supabase Auth le crea una cuenta real → esa cuenta queda ligada a su barbería (`businesses.owner_user_id`). Al iniciar sesión (login normal, no `/admin`), el sistema busca "¿qué barbería tiene `owner_user_id` igual a mi id?" y le muestra **solo esa**, para editarla.

2. **El administrador de la plataforma (Soluciones)** es una cuenta especial marcada con una bandera (`app_metadata.is_platform_admin = true`) directamente en la base de datos — **nadie puede ponerse esa bandera a sí mismo**, ni siquiera viendo el código, porque solo se puede escribir con acceso directo a la base de datos (lo que yo, como asistente con acceso a Supabase, puedo hacer; un usuario normal del sitio no). Esta cuenta entra por `/admin`, no por el login normal, y ve **todas** las barberías, sin ser dueña de ninguna.

   - **Cuenta actual de administrador: `solucionesiamax@gmail.com`**. Esta cuenta **no debe ser dueña de ninguna barbería** — si alguna vez una barbería queda con `owner_user_id` apuntando a esta cuenta, es un error y hay que desvincularla (poner `owner_user_id = null` en esa barbería).

3. **Confirmación de cuenta automática:** Supabase por defecto exige que el usuario confirme su correo antes de poder iniciar sesión. Como este proyecto promete "regístrate solo, sin pasos manuales", se creó un **disparador (trigger) en la base de datos** sobre `auth.users` que marca el correo como confirmado automáticamente al crearse la cuenta, sin que nadie tenga que revisar su email. Esto ya está funcionando y probado.

4. **Caso especial ya resuelto:** si alguien borra su barbería y luego intenta registrar una barbería nueva **con el mismo correo**, Supabase no le da una sesión nueva (por seguridad, para evitar que alguien adivine si un correo ya existe). El código ya maneja este caso: si no hay sesión nueva, intenta iniciar sesión con la misma contraseña que la persona acaba de escribir. Si no coincide, le avisa que ya existe una cuenta con ese correo y le sugiere usar "Iniciar sesión" o recuperar su contraseña.

---

## 6. El panel maestro de administrador (`/admin`)

Muestra una tarjeta por cada barbería con:
- Nombre y estado (activa / apagada)
- Fecha de inicio (`created_at`)
- Fecha de próximo pago (`next_payment_due`, calculada automáticamente como un mes después de creada, y editable)
- Cantidad de profesionales (cuenta en vivo desde `staff`)
- Tres botones: **"Continuar (pagó)"** (extiende el próximo pago un mes y enciende la barbería si estaba apagada), **"Apagar"/"Encender"**, **"Eliminar"** (con confirmación, borra todo en cascada: staff, servicios, horarios, citas)

**Importante:** apagar una barbería (`is_active = false`) realmente bloquea su página pública — se verificó que la página de reservas revisa este campo y muestra "no encontrada" si está apagada. Esto no era así al principio; se corrigió explícitamente.

---

## 7. ⚠️ Problema activo sin resolver: Netlify pausado por créditos

El equipo de Netlky (`SolucionesIAmaX's team`, plan **Free**, creado el 21 de noviembre de 2026) se quedó sin saldo normal y está corriendo con "créditos operativos". Esto significa:

- **Los sitios ya publicados siguen funcionando** (confirmado, responde `HTTP 200`).
- **Los despliegues nuevos están pausados** — cualquier cambio que se suba a GitHub se queda esperando y Netlify lo marca como `skipped: "Skipped due to account credit usage exceeded"`.

**Esto quiere decir que el código en GitHub puede estar más adelantado que lo que se ve en la página real.** Antes de decirle al dueño "ya está resuelto" por cualquier bug, hay que verificar con la herramienta de Netlify si el último despliegue relevante quedó en estado `ready` (publicado) o `skipped` (pausado).

**No tengo (el asistente) acceso a la sección de facturación de Netlify para ver la fecha exacta de reinicio de créditos.** Eso solo se puede ver entrando a `app.netlify.com` → Team settings → Billing. El dueño del proyecto tiene que resolver esto desde ahí (agregar medio de pago o esperar el ciclo).

---

## 8. Bugs ya corregidos (para no repetir el mismo trabajo)

1. Error de sintaxis JavaScript que dejaba toda la página en negro (un `;` de más).
2. Un regex mal escrito (`/^\/, ''` en vez de `/^\//, ''`) que también rompía el router.
3. Una etiqueta `</script>` corrupta (bytes inválidos) que hacía que el navegador tragara el siguiente bloque de script como texto plano.
4. Doble-codificación de UTF-8 en **278 lugares** del archivo (tildes, eñes y emojis corruptos, incluido el mensaje de confirmación de WhatsApp) — corregido de una sola vez revirtiendo la codificación.
5. Bug de doble-reserva: el sistema solo comparaba la hora de **inicio** de una cita, no el rango completo — una cita de 30 minutos a las 9:00 no bloqueaba el bloque de las 9:15. Corregido comparando rangos completos de tiempo.
6. Los bloqueos de alimentación y las fechas especiales se guardaban pero nunca se consultaban al mostrar horarios disponibles — corregido.
7. Un bloqueo especial de "horas específicas" (ej. 2pm-3pm) se guardaba como "día completo cerrado" en vez de respetar su rango de horas — corregido guardando y usando `open_time`/`close_time` reales.
8. Hueco de seguridad grave: las 9 tablas estaban completamente abiertas a cualquiera con la llave pública (lectura, escritura y borrado). Se corrigió con políticas RLS que exigen ser el dueño autenticado para escribir/borrar, manteniendo lectura pública solo donde es necesario (el "menú" de la barbería), y cerrando por completo el acceso a datos de clientes y códigos de staff.
9. Typo en la URL de conexión a Supabase (le faltaba una letra) que impedía crear barberías nuevas — corregido.
10. El botón de "avisar a Soluciones que se creó una barbería nueva" enviaba el mensaje de WhatsApp al número del barbero recién creado en vez de al número de Soluciones (`3337458042`) — corregido.
11. El botón "Powered by Netlify" (que no se puede quitar, es de la plataforma) chocaba visualmente con los botones de navegación — se resolvió moviendo los botones de navegación a la izquierda, dejando el lado derecho libre.

---

## 9. Pendiente / decisiones que faltan por tomar

- [ ] El panel del barbero no permite editar bloqueos especiales ni fechas especiales todavía — solo se crean una vez, durante el registro inicial.
- [ ] Decidir si la Edge Function vieja de Supabase llamada `registro` (un formulario de onboarding alterno, de 5 pasos, que no está conectado al flujo actual) se debe borrar o se va a reutilizar para algo.
- [ ] No existe ninguna pasarela de pago automática (Nequi, Wompi, etc.) — el cobro hoy es 100% manual: el barbero paga por fuera de la app, y Soluciones confirma el pago manualmente desde `/admin` con el botón "Continuar (pagó)".
- [ ] Revisar y mejorar el diseño visual del panel (hoy es funcional pero muy simple).
- [ ] Resolver el tema de créditos de Netlify (sección 7) — bloqueante para publicar cualquier cambio nuevo.
- [ ] El dueño mencionó querer, en el futuro, poder agregar profesionales adicionales a una barbería que empieza con uno solo — no implementado todavía, es una conversación pendiente sobre cómo se cobraría ese profesional extra.

---

## 10. Datos de referencia

- Proyecto Supabase: `wfgktdfvizioozzjubtm`
- Repositorio: `SolucionesIAmaX/solucionesiamax-app`, rama `main`
- Sitio: `solucionesiamax-app.netlify.app`
- Panel administrador: `solucionesiamax-app.netlify.app/admin`
- Cuenta administrador: `solucionesiamax@gmail.com`
- Tag de respaldo anterior en GitHub: `respaldo-2026-12-06`

---

## 11. Lecciones aprendidas (para no repetir errores de proceso)

- Pegar archivos base64 grandes manualmente es propenso a errores de transcripción — siempre usar herramientas que lean/escriban archivos directamente, nunca copiar y pegar contenido largo a mano.
- Las funciones llamadas por `onclick=""` en el HTML deben exponerse explícitamente con `window.nombreFuncion = nombreFuncion` si están declaradas dentro de un IIFE `(function(){...})()` — si no, el botón no hace nada y no hay error visible en consola fácil de detectar sin probarlo.
- Supabase pausa el proyecto solo tras 7 días de inactividad — si aparecen errores de "database not accessible", lo primero es verificar/reactivar el proyecto.
- Antes de cualquier cambio, **siempre** descargar el archivo real desde GitHub (nunca asumir su contenido de memoria) y validar la sintaxis JavaScript (`node --check`) antes de subir — varios bugs de este proyecto ya existían desde antes de cualquier cambio reciente, y solo se pudo confirmar eso comparando contra el archivo original descargado.
- Después de subir un cambio a GitHub, **siempre verificar en Netlify** que el despliegue haya quedado en `ready`, no en `skipped` — no asumir que "subido a GitHub" es lo mismo que "publicado".
- El sitio de Supabase requiere configurar "Site URL" y "Redirect URLs" en Authentication → URL Configuration para que los links de recuperación de contraseña funcionen correctamente (si no, redirigen a `localhost:3000` por defecto, que no existe para el usuario final).
- Siempre que sea posible, **probar los cambios de verdad** contra la base de datos real (crear datos de prueba, verificar el resultado, y borrar los datos de prueba después) en vez de solo revisar el código a simple vista.
