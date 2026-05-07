# Inbox Cleaner SaaS — MVP

## Objetivo

Crear un SaaS que ayude a usuarios a detectar newsletters, promociones y correos recurrentes, y facilitar la desuscripción de forma segura y transparente.

## Principios del producto

- Privacidad primero.
- No vender datos del usuario.
- No leer ni almacenar cuerpos completos de emails salvo que sea estrictamente necesario.
- Usar los mínimos permisos posibles.
- El usuario debe confirmar acciones importantes.
- Nada de borrado automático en el MVP.
- El usuario puede desconectar su cuenta en cualquier momento.

## Usuario objetivo inicial

Usuarios particulares con una cuenta Gmail saturada de newsletters, promociones y correos recurrentes.

## MVP incluido

### Autenticación

- El usuario puede registrarse/iniciar sesión.
- El usuario puede acceder a un dashboard privado.
- Las rutas privadas están protegidas.

### Conexión con Gmail

- El usuario puede conectar su cuenta Gmail mediante OAuth.
- El sistema guarda la conexión de forma segura.
- El usuario puede revocar/desconectar su cuenta Gmail.

### Escaneo de correos

- El sistema analiza una cantidad limitada de emails recientes.
- El sistema solo usa metadatos y cabeceras cuando sea posible.
- El sistema detecta posibles newsletters mediante:
  - List-Unsubscribe
  - remitente recurrente
  - dominio
  - frecuencia
  - fecha del último email

### Dashboard

- El usuario ve una lista de suscripciones detectadas.
- Cada elemento muestra:
  - nombre del remitente
  - email o dominio
  - número aproximado de emails encontrados
  - último email recibido
  - método de desuscripción disponible
  - estado actual

### Acciones

- El usuario puede marcar una suscripción como ignorada.
- El usuario puede iniciar una desuscripción.
- El sistema muestra confirmación antes de ejecutar la acción.
- El sistema registra intentos de desuscripción.

### Seguridad y privacidad

- Los tokens de OAuth deben almacenarse cifrados.
- No se deben exponer secretos en frontend.
- No se deben guardar cuerpos completos de emails.
- El usuario solo puede acceder a sus propios datos.
- Debe existir una página básica de privacidad.

## Fuera del MVP

- Outlook.
- Yahoo/iCloud/IMAP.
- App móvil.
- IA avanzada.
- Limpieza automática sin confirmación.
- Borrado masivo automático.
- Planes familiares.
- Multiusuario por organización.
- Panel de administración.
- Extensión de navegador.
- Auditoría de seguridad externa.
- Soporte completo para todos los formatos raros de unsubscribe.

## Stack inicial

- Next.js
- React
- TypeScript
- Tailwind CSS
- shadcn/ui
- PostgreSQL
- Prisma
- Auth.js
- Gmail API
- Stripe más adelante
- Sentry más adelante
- Vercel para frontend
- Railway/Supabase/Neon para base de datos

## Métrica de éxito del MVP

El MVP se considera válido si:

- Un usuario puede registrarse.
- Puede conectar Gmail.
- Puede escanear correos recientes.
- Puede ver al menos 10 posibles suscripciones detectadas.
- Puede iniciar una acción de desuscripción.
- Puede desconectar su cuenta.
- La app está desplegada.
- No almacena cuerpos completos de email.
- Hay logs básicos de errores.
- Hay tests para la lógica crítica de detección.