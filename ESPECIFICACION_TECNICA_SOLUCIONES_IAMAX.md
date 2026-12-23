# Especificación técnica — Soluciones IAmax
### Plataforma de reservas para barberías (SaaS multi-tenant, auto-servicio)

Este documento es una **especificación completa y autosuficiente**. Cualquier persona, con cualquier asistente de IA, debería poder usar este documento para construir una plataforma funcionalmente idéntica a la que ya existe, sin necesitar ver el código original ni hacer preguntas adicionales sobre el "qué" o el "por qué" de cada pieza.

---

## 1. Visión del producto

Una plataforma donde **cualquier barbero se registra solo**, sin que nadie lo ayude manualmente, y en **4 pasos** queda con:
- Una barbería configurada (nombre, logo, servicios, horarios)
- Un **link público único** para que sus clientes reserven citas
- Una **cuenta de acceso real** para volver a entrar y editar su barbería cuando quiera

La empresa dueña de la plataforma (en este caso, "Soluciones IAmax") cobra una suscripción mensual a cada barbero, y controla desde un **panel maestro separado** quién sigue activo y quién no.

**Principio de diseño más importante:** nada de esto requiere intervención manual de un humano del lado de la plataforma para que un cliente nuevo se registre, cree su negocio, y empiece a recibir reservas. Solo se necesita intervención humana para cobrar y para administrar (activar/desactivar/eliminar) cuentas.

---

## 2. Arquitectura general (las 4 piezas)

| Pieza | Rol | Tecnología recomendada |
|---|---|---|
| **Frontend** | Toda la interfaz: registro, login, paneles, página pública de reservas | Un único archivo HTML con JavaScript vanilla (sin framework), o equivalente — ver sección 4 sobre por qué esta elección |
| **Control de versiones** | Guarda el código, permite rastrear cambios y volver atrás | GitHub (o cualquier repositorio git) |
| **Hosting** | Publica el frontend como sitio web real, se actualiza solo con cada cambio en el repositorio | Netlify (o cualquier hosting estático con despliegue continuo desde git) |
| **Backend-as-a-service** | Base de datos + autenticación de usuarios, todo en un solo servicio | Supabase (Postgres + Auth + API REST automática) |

**Por qué esta combinación:** permite construir un SaaS completo **sin escribir ni mantener un servidor backend propio**. El frontend habla directamente con la base de datos a través de una API REST que Supabase genera automáticamente, protegida por reglas de seguridad a nivel de fila (Row Level Security / RLS) en vez de lógica de servidor. Esto reduce drásticamente la superficie de mantenimiento, al costo de que **toda la seguridad depende de que las políticas de RLS estén bien diseñadas desde el día uno** (ver sección 6).

**Flujo de una petición:**
```
Navegador pide dominio.com/lo-que-sea
        ↓
Hosting sirve siempre el mismo archivo (index.html)
        ↓
Un script "router" (al inicio del archivo) mira la URL y decide qué sección mostrar
        ↓
Esa sección le habla directamente a la base de datos usando una llave pública
   (la llave es pública a propósito: la seguridad vive en las políticas RLS,
   no en ocultar la llave)
```

---

## 3. Modelo de datos completo (9 tablas)

```sql
-- Cada barbería / negocio
CREATE TABLE businesses (
  id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_user_id   uuid REFERENCES auth.users(id) ON DELETE SET NULL, -- a quién pertenece
  owner_name      text,
  owner_email     text,
  owner_phone     text,
  name            text NOT NULL,
  slug            text UNIQUE NOT NULL,         -- usado en la URL pública
  slogan          text,
  description     text,
  city            text,
  maps_url        text,
  logo_url        text,                          -- imagen como base64 (ver sección 7)
  whatsapp_number text,
  is_active       boolean DEFAULT true,          -- el "interruptor" del panel maestro
  next_payment_due date,                         -- fecha de próximo cobro
  created_at      timestamptz DEFAULT now(),
  updated_at      timestamptz DEFAULT now()
);

-- Los profesionales de cada negocio (normalmente empieza con 1)
CREATE TABLE staff (
  id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id     uuid REFERENCES businesses(id) ON DELETE CASCADE,
  full_name       text NOT NULL,
  photo_url       text,
  whatsapp_number text,
  is_active       boolean DEFAULT true
);

-- El menú de servicios que ofrece cada negocio
CREATE TABLE services (
  id               uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id      uuid REFERENCES businesses(id) ON DELETE CASCADE,
  name             text NOT NULL,
  duration_minutes integer NOT NULL,  -- CLAVE: define el tamaño del bloque de reserva
  price            integer,
  display_order    integer DEFAULT 0,
  is_active        boolean DEFAULT true
);

-- Horario de atención, uno por día de la semana (0=domingo .. 6=sábado)
CREATE TABLE business_hours (
  id                    uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id           uuid REFERENCES businesses(id) ON DELETE CASCADE,
  day_of_week           integer NOT NULL,  -- 0-6
  open_time             time,
  close_time            time,
  is_open               boolean DEFAULT true,
  slot_duration_minutes integer DEFAULT 15  -- granularidad de los bloques de hora
);

-- Bloqueos recurrentes (ej. hora de almuerzo todos los días)
CREATE TABLE blocked_slots (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id uuid REFERENCES businesses(id) ON DELETE CASCADE,
  staff_id    uuid REFERENCES staff(id) ON DELETE CASCADE,
  day_of_week integer,  -- NULL = aplica todos los días
  start_time  time NOT NULL,
  end_time    time NOT NULL,
  reason      text,
  is_active   boolean DEFAULT true
);

-- Bloqueos de una fecha puntual (ej. "cita médica el 24 de diciembre, 2pm-3pm")
CREATE TABLE special_dates (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id uuid REFERENCES businesses(id) ON DELETE CASCADE,
  staff_id    uuid REFERENCES staff(id) ON DELETE CASCADE,
  date        date NOT NULL,
  is_open     boolean DEFAULT false,
  open_time   time,   -- si se llenan estos dos campos, solo bloquea ESE rango,
  close_time  time,   -- no el día completo (ver lección aprendida en sección 9)
  label       text
);

-- Las citas reservadas por los clientes finales (contiene datos personales)
CREATE TABLE appointments (
  id               uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id      uuid REFERENCES businesses(id) ON DELETE CASCADE,
  staff_id         uuid REFERENCES staff(id) ON DELETE CASCADE,
  service_id       uuid REFERENCES services(id) ON DELETE CASCADE,
  client_name      text NOT NULL,
  client_phone     text NOT NULL,
  appointment_date date NOT NULL,
  start_time       time NOT NULL,
  end_time         time NOT NULL,  -- CLAVE: se usa para detectar choques de horario
  status           text DEFAULT 'confirmed',
  created_at       timestamptz DEFAULT now()
);

-- Códigos de acceso internos de cada profesional (sensible)
CREATE TABLE staff_access (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  staff_id   uuid REFERENCES staff(id) ON DELETE CASCADE,
  access_code text NOT NULL
);

-- Horarios individuales por profesional (si un negocio tiene más de uno)
CREATE TABLE staff_schedules (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  staff_id    uuid REFERENCES staff(id) ON DELETE CASCADE,
  day_of_week integer,
  start_time  time,
  end_time    time
);
```

---

## 4. Por qué un solo archivo `index.html` con un "router" interno

En vez de tener páginas separadas (`/registro.html`, `/panel.html`, etc.), **toda la aplicación vive en un único archivo HTML**, y un pequeño script al principio decide qué sección mostrar según la URL (`window.location.pathname`):

```js
(function() {
  var slug = window.location.pathname.replace(/^\//, '').split('/')[0];
  var isRegistro = !slug || slug === '' || slug === 'registro' || slug === 'index.html';
  var isAdmin = slug === 'admin';

  if (isAdmin) {
    document.getElementById('app-admin').style.cssText = 'display:block';
  } else if (isRegistro) {
    document.getElementById('app-onboarding').style.cssText = 'display:flex';
  } else {
    document.getElementById('app-barberia').style.cssText = 'display:block';
    // slug = el nombre de la barbería a cargar
  }
})();
```

Esto crea **tres secciones**, cada una con su propio bloque `<script>` independiente (y su propia conexión a la base de datos), inicialmente ocultas por CSS (`display:none`), y el router activa solo la que corresponde:

1. **`#app-onboarding`** (URL raíz, `/registro`) — contiene, todo junto: pantalla de bienvenida, login, los 4 pasos de registro, pantalla de éxito, el panel de edición del barbero, y la pantalla de "nueva contraseña" (para links de recuperación de correo).
2. **`#app-admin`** (URL `/admin`) — el panel maestro de la plataforma.
3. **`#app-barberia`** (cualquier otra URL) — la página pública de reservas de esa barbería específica.

**Ventaja de este enfoque:** un solo despliegue, cero configuración de rutas en el servidor, y es trivial de alojar en cualquier hosting estático. **Desventaja:** el archivo crece bastante (100KB+); si el proyecto escala mucho más, separar en archivos/rutas reales sería razonable, pero para el tamaño de este producto no es necesario.

**Orden de los scripts importa:** el router debe ejecutarse (y dejar listas variables globales como `window.__APP_SLUG`) **antes** de que cualquier otro script dependa de esas variables. Si se insertan scripts nuevos, deben colocarse físicamente después del router en el HTML.

---

## 5. Los tres niveles de acceso (modelo de autenticación)

### Nivel 1 — Barbero dueño de un negocio
Se registra con correo + contraseña. El sistema de autenticación (Supabase Auth) le crea una cuenta real, y esa cuenta se liga a su fila en `businesses` (`owner_user_id`). Al iniciar sesión, el sistema busca "¿qué negocio tiene `owner_user_id` igual al mío?" y le muestra **solo ese**, para editarlo.

### Nivel 2 — Administrador de la plataforma
Una cuenta especial, marcada con una bandera que **solo puede escribirse con acceso directo a la base de datos** (nunca desde el navegador, ni siquiera viendo el código fuente):

```sql
UPDATE auth.users
SET raw_app_meta_data = raw_app_meta_data || '{"is_platform_admin": true}'::jsonb
WHERE email = 'correo-del-dueño-de-la-plataforma@dominio.com';
```

Esta bandera queda dentro del `app_metadata` del usuario, que viaja codificado dentro del token de sesión (JWT) que Supabase entrega al iniciar sesión. El frontend decodifica ese token (solo la parte pública, sin verificar firma, porque la verificación real la hace el propio servidor de Supabase al procesar cada petición) para decidir si mostrar el panel de administrador:

```js
function decodeJWT(token) {
  const payload = token.split('.')[1];
  return JSON.parse(atob(payload.replace(/-/g,'+').replace(/_/g,'/')));
}
const claims = decodeJWT(session.access_token);
const esAdmin = claims?.app_metadata?.is_platform_admin === true;
```

Y las políticas de seguridad en la base de datos (sección 6) usan ese mismo campo, leído directamente del JWT en el servidor, para decidir qué puede tocar esa cuenta.

### Nivel 3 — Confirmación de cuenta automática
Por defecto, los sistemas de autenticación modernos exigen confirmar el correo antes de dejar iniciar sesión. Como el producto promete registro 100% automático, se usa un **disparador (trigger)** en la base de datos que confirma la cuenta en el instante en que se crea, sin esperar a que el usuario revise su email:

```sql
CREATE OR REPLACE FUNCTION auto_confirm_new_user()
RETURNS trigger AS $$
BEGIN
  IF NEW.email_confirmed_at IS NULL THEN
    NEW.email_confirmed_at := now();
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER trg_auto_confirm_new_user
  BEFORE INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION auto_confirm_new_user();
```

### Caso especial a manejar: re-registro con un correo ya usado
Si alguien borra su negocio y luego intenta registrar uno nuevo **con el mismo correo**, el sistema de autenticación no entrega una sesión nueva (por diseño, para no revelar si un correo ya existe). Hay que manejarlo explícitamente en el flujo de registro:

```js
const { data: authData, error: authErr } = await sb.auth.signUp({ email, password });
let ownerUserId = authData.user?.id;

if (!authData.session) {
  // El correo ya tenía cuenta. Intentar iniciar sesión con la misma contraseña.
  const { data: signInData, error: signInErr } = await sb.auth.signInWithPassword({ email, password });
  if (signInErr) {
    // avisar: "ya existe una cuenta con ese correo, usa iniciar sesión o recupera tu contraseña"
    return;
  }
  ownerUserId = signInData.user.id;
}
```

---

## 6. Modelo de seguridad (Row Level Security) — la parte más crítica

**Regla de oro:** en una arquitectura donde el frontend habla directo con la base de datos usando una llave pública, **las políticas RLS SON la seguridad completa del sistema**. No hay ningún servidor intermedio validando nada. Si una tabla queda con una política demasiado abierta, cualquiera con la llave pública (visible en el código fuente de cualquier navegador) puede leerla o modificarla.

**Error más grave y más fácil de cometer:** dejar políticas tipo `FOR ALL USING (true)` "para que funcione rápido durante el desarrollo" y olvidarlas así en producción. Esto expone datos de clientes y permite que cualquiera borre o edite el negocio de cualquier otra persona.

### Principio de diseño correcto:

| Tabla | Lectura pública | Escritura/borrado |
|---|---|---|
| `businesses`, `staff`, `services`, `business_hours`, `blocked_slots`, `special_dates` | **Sí** — es el "menú" público que necesita la página de reservas | Solo el dueño autenticado de ESE negocio específico |
| `appointments` (contiene nombre/teléfono de clientes) | **No** | Crear (`INSERT`): público (un cliente anónimo reserva sin cuenta). Leer/editar/borrar: solo el dueño del negocio |
| `staff_access` (códigos internos) | **No, nunca** | Solo el dueño del negocio al que pertenece ese profesional |

```sql
-- Función reutilizable: ¿el usuario actual es dueño de este negocio?
CREATE OR REPLACE FUNCTION is_business_owner(biz_id uuid)
RETURNS boolean AS $$
  SELECT EXISTS (
    SELECT 1 FROM businesses b WHERE b.id = biz_id AND b.owner_user_id = auth.uid()
  );
$$ LANGUAGE sql STABLE;

-- Patrón repetido en cada tabla con business_id:
CREATE POLICY public_read_services ON services FOR SELECT USING (true);
CREATE POLICY owner_insert_services ON services FOR INSERT WITH CHECK (is_business_owner(business_id));
CREATE POLICY owner_update_services ON services FOR UPDATE USING (is_business_owner(business_id));
CREATE POLICY owner_delete_services ON services FOR DELETE USING (is_business_owner(business_id));

-- businesses: el administrador de la plataforma también puede tocar cualquier fila
CREATE OR REPLACE FUNCTION is_platform_admin()
RETURNS boolean AS $$
  SELECT COALESCE((auth.jwt() -> 'app_metadata' ->> 'is_platform_admin')::boolean, false);
$$ LANGUAGE sql STABLE;

CREATE POLICY admin_update_businesses ON businesses FOR UPDATE USING (is_platform_admin());
CREATE POLICY admin_delete_businesses ON businesses FOR DELETE USING (is_platform_admin());
```

### El problema de las citas (appointments) y la solución con una vista pública

La página de reservas necesita saber qué horarios están ocupados, **sin exponer el nombre ni el teléfono del cliente** a cualquiera que inspeccione las peticiones de red. La solución: una vista de solo lectura que expone únicamente lo necesario:

```sql
CREATE OR REPLACE VIEW public_appointment_slots AS
  SELECT business_id, appointment_date, start_time, end_time, status FROM appointments;
GRANT SELECT ON public_appointment_slots TO anon, authenticated;
```

La tabla `appointments` en sí misma queda con lectura restringida solo al dueño; la página pública consulta siempre la vista, nunca la tabla directamente.

---

## 7. Manejo de imágenes (sin un servidor de archivos)

Como no hay backend propio, las fotos (logo, foto del profesional) se procesan **en el navegador del usuario** y se guardan como texto (base64) directamente en la fila de la base de datos:

```js
function procesarImagen(file, onSuccess, onError) {
  const validos = ['image/jpeg','image/jpg','image/png','image/webp'];
  if (!validos.includes(file.type)) { onError('Solo se aceptan JPG, PNG o WEBP'); return; }
  if (file.size > 5*1024*1024) { onError('No puede pesar más de 5MB'); return; }
  const r = new FileReader();
  r.onload = e => {
    const img = new Image();
    img.onload = () => {
      // redimensionar a maximo 800px de lado mas largo, y comprimir a JPEG calidad 0.85
      // (evita payloads gigantes que puedan fallar al insertarse)
      // ... dibujar en un <canvas> y exportar con canvas.toDataURL('image/jpeg', 0.85)
      onSuccess(dataUrl);
    };
    img.src = e.target.result;
  };
  r.readAsDataURL(file);
}
```

**Importante:** esto es aceptable para un producto en etapa inicial, pero no escala indefinidamente (cada fila de `businesses`/`staff` puede pesar cientos de KB). Si el producto crece, migrar a un bucket de almacenamiento de archivos (ej. Supabase Storage) y guardar solo la URL sería la mejora natural.

---

## 8. La lógica de disponibilidad de horarios (el corazón del producto)

Este es el cálculo más delicado del sistema: decidir qué bloques de hora mostrar como disponibles en la página pública.

**Principio correcto:** nunca comparar solo la hora de **inicio** de una cita contra el bloque candidato — hay que comparar **rangos completos de tiempo**, porque una cita de 30 minutos ocupa más de un bloque de 15 minutos.

```js
const toMin = t => { const [h,m] = t.slice(0,5).split(':').map(Number); return h*60+m; };

// Reunir TODO lo que ocupa tiempo ese día: citas + bloqueo de almuerzo + fechas especiales
const ocupados = [
  ...citas.map(c => ({ start: toMin(c.start_time), end: toMin(c.end_time) })),
  ...bloqueosRecurrentesDeEseDia.map(b => ({ start: toMin(b.start_time), end: toMin(b.end_time) })),
  ...fechasEspecialesDeEseDia.filter(f => f.open_time && f.close_time)
      .map(f => ({ start: toMin(f.open_time), end: toMin(f.close_time) }))
];

const estaOcupado = (slotStart, duracionServicio) => {
  const slotEnd = slotStart + duracionServicio;
  // dos rangos se solapan si uno empieza antes de que el otro termine, en ambas direcciones
  return ocupados.some(o => slotStart < o.end && slotEnd > o.start);
};
```

**Los tres tipos de bloqueo que deben combinarse:**
1. `appointments` — citas ya confirmadas (vía la vista pública, sección 6)
2. `blocked_slots` con `day_of_week = NULL` — se repite todos los días (ej. almuerzo)
3. `special_dates` de esa fecha exacta, usando su `open_time`/`close_time` como rango de bloqueo (no un booleano de "día completo", salvo que de verdad se quiera bloquear el día entero, en cuyo caso el rango simplemente cubre todo el horario de atención)

---

## 9. Lecciones de diseño (para no repetir errores ya cometidos)

1. **Nunca mezclar "¿quién puede ver esto?" con "¿quién es dueño de esto?".** La cuenta de administrador de la plataforma **no debe** quedar registrada como dueña de ningún negocio individual — son roles distintos, incluso si es la misma persona operando ambos.
2. **Un campo booleano para "bloqueo de día completo" es una trampa.** Es mejor guardar siempre un rango de horas real (`open_time`/`close_time`); un "día completo" es simplemente un rango que cubre todo el horario de atención. Esto evita el bug de que un bloqueo parcial termine bloqueando el día entero por error de diseño.
3. **Las funciones llamadas desde `onclick=""` en HTML deben exponerse explícitamente** (`window.nombreFuncion = nombreFuncion`) si el JavaScript está envuelto en un IIFE — si no, el botón no hace nada y no hay ningún error visible fácil de detectar.
4. **Siempre comprimir imágenes del lado del cliente** antes de guardarlas como base64, o los payloads pueden fallar silenciosamente (error de red genérico tipo "Failed to fetch") en vez de dar un mensaje claro de "imagen muy grande".
5. **Verificar que la URL de conexión al backend no tenga errores de tipeo** — un solo carácter mal escrito en la URL de la base de datos produce errores de red confusos ("Failed to fetch") que parecen un bug de código cuando en realidad es un dato mal copiado.
6. **Configurar explícitamente las URLs de redirección de autenticación** (Site URL / Redirect URLs) apuntando al dominio real de producción — si no, los links de recuperación de contraseña por correo redirigen a una dirección de desarrollo que no existe para el usuario final.
7. **Probar cada cambio contra la base de datos real** (crear datos de prueba, verificar, borrar) en vez de solo leer el código — varios bugs de este tipo de proyecto solo se detectan ejecutando la lógica de verdad, no revisándola a simple vista.
8. **Verificar que el despliegue realmente se publicó** antes de dar por resuelto cualquier cambio — subir código a un repositorio no garantiza que el hosting ya lo esté sirviendo (puede estar en cola, pausado por límites de plan, o fallido).

---

## 10. Guía de construcción paso a paso (orden recomendado)

1. Crear el proyecto en el backend-as-a-service (Supabase o equivalente) y las 9 tablas de la sección 3.
2. Activar RLS en todas las tablas desde el primer día, con las políticas de la sección 6 — **nunca dejar una tabla sin RLS "para probar más rápido"**.
3. Crear el repositorio de código y conectarlo al hosting con despliegue automático.
4. Construir el router (sección 4) y las tres secciones vacías (`#app-onboarding`, `#app-admin`, `#app-barberia`).
5. Construir el flujo de registro de 4 pasos (cuenta → datos del negocio → servicios → horarios), terminando en la creación real de la cuenta de autenticación + la fila en `businesses`.
6. Construir la página pública de reservas, con la lógica de disponibilidad de la sección 8.
7. Construir el login y el panel de edición del barbero (logo, foto, servicios, horarios, bloqueos, datos del negocio).
8. Marcar manualmente una cuenta como administrador de la plataforma (sección 5, nivel 2) y construir el panel maestro: lista de negocios, con fecha de inicio, próximo pago, cantidad de profesionales, y botones de activar/apagar/eliminar.
9. Probar de principio a fin: registrar un negocio de prueba, reservar una cita, confirmar que los límites de seguridad bloquean a un "dueño normal" de tocar el negocio de otro, y que el administrador sí puede.
10. Documentar el estado del proyecto en un archivo dentro del propio repositorio, para que cualquier persona o asistente de IA que continúe el trabajo tenga contexto completo sin preguntas adicionales.

---

## 11. Lo que NO está incluido en esta versión (y se podría agregar después)

- Pasarela de pago automática (hoy el cobro es manual, confirmado por el administrador desde el panel maestro)
- Almacenamiento de imágenes en un servicio de archivos dedicado (hoy son base64 en la base de datos)
- Recordatorios automáticos de citas (por WhatsApp o calendario)
- Múltiples profesionales con horarios y comisiones independientes dentro de un mismo negocio (la tabla `staff_schedules` existe mas no esta explotada completamente)
- Panel de reportes/analítica para el dueño del negocio o para el administrador de la plataforma
