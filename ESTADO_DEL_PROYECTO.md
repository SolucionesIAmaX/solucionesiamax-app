# Estado del proyecto — Soluciones IAmax
_Respaldo generado: 2026-12-06 · Tag de GitHub: `respaldo-2026-12-06` · Commit: `d8feb55f3f6a585290f0bb9164332bc781e2635d`_

## Qué es esto
Plataforma de reservas para barberías. Un barbero se registra solo (sin intervención manual),
crea su barbería en 4 pasos, y obtiene un link público para que sus clientes reserven citas.
El dueño también puede iniciar sesión y entrar a un panel básico para editar su barbería.

## Stack técnico
- **Base de datos**: Supabase, proyecto `wfgktdfvizioozzjubtm` (9 tablas, con RLS activo y corregido)
- **Código**: un solo archivo `index.html` con router interno (detecta por la URL si mostrar
  el onboarding/login/panel o la página pública de una barbería)
- **Repositorio**: GitHub `SolucionesIAmaX/solucionesiamax-app`, rama `main`
- **Hosting**: Netlify, conectado al repo — se despliega solo con cada push. URL pública:
  `solucionesiamax-app.netlify.app`
- **Autenticación**: Supabase Auth (email + contraseña), con auto-confirmación de cuentas vía
  trigger de base de datos (para no romper el flujo de "regístrate solo, sin pasos manuales")

## Lo que ya funciona (probado de verdad, no solo revisado a ojo)
1. **Registro de barbería** en 4 pasos → crea cuenta de acceso real + negocio + servicios + horarios
2. **Página pública de reserva** por barbería (`/slug-de-la-barberia`)
3. **Cálculo de horarios disponibles** respeta: citas ya tomadas (por rango completo, no solo
   hora de inicio), bloqueo de alimentación, y bloqueos/fechas especiales (por su rango real de horas)
4. **Mensaje de WhatsApp** de confirmación de cita con emojis y tildes correctos (ya no corrupto)
5. **Login** (`Iniciar sesión`) + **recuperación de contraseña** por correo
6. **Panel básico** tras iniciar sesión: cambiar logo, cambiar foto del barbero/portada,
   agregar o quitar servicios
7. **Seguridad de datos (RLS)**: cada barbero solo puede editar/borrar SU barbería; los datos
   de clientes (nombre, teléfono de citas) y los códigos de acceso de staff ya NO son públicos;
   la página de reservas sigue funcionando para cualquiera via una vista pública sin datos
   sensibles (`public_appointment_slots`)

## Pendiente / próximos pasos sugeridos
- [ ] Panel: agregar edición de horarios, bloqueos especiales y datos del negocio (nombre,
      eslogan, descripción) — hoy solo se pueden cambiar fotos y servicios
- [ ] Revisar y arreglar: los bloqueos especiales de horas específicas (ej. "Bloquear horas
      específicas") actualmente SÍ respetan su rango de horas correctamente, pero no hay forma
      de editarlos ni borrarlos desde el panel todavía, solo se crean en el registro inicial
- [ ] Decidir si la Edge Function `registro` (un formulario de onboarding alterno, viejo, dentro
      de Supabase) se debe eliminar o si sigue en uso — no está conectada al flujo actual
- [ ] Revisar diseño/visual general del panel (hoy es funcional pero muy simple)
- [ ] Considerar agregar recordatorios automáticos / integración de calendario (mencionado en
      el texto de la pantalla de éxito del registro, pero no implementado)

## Barbería real en producción
- Nombre: SolucionesIAmaX
- Slug: `solucionesiamax`
- Dueño vinculado a una cuenta de acceso real (Supabase Auth)

## Lecciones aprendidas (para no repetir)
- Pegar archivos base64 grandes manualmente es propenso a errores — mejor usar herramientas
  que lean/escriban archivos directamente
- Las funciones llamadas por `onclick=""` deben exponerse con `window.nombreFuncion = nombreFuncion`
  si están dentro de un IIFE `(function(){...})()`
- Supabase se pausa solo tras 7 días de inactividad — si hay errores "database not accessible",
  verificar/reactivar el proyecto primero
- Antes de cualquier cambio, SIEMPRE descargar el archivo real de GitHub y validar sintaxis
  (`node --check`) antes de subir — varios bugs encontrados en este proyecto ya existían desde
  antes y no fueron introducidos por los cambios, pero solo se confirmó comparando contra el
  original descargado
- El sitio Supabase requiere configurar "Site URL" y "Redirect URLs" en Authentication → URL
  Configuration para que los links de recuperación de contraseña funcionen (si no, redirigen a
  `localhost:3000` por defecto)
