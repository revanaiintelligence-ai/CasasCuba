# CHANGELOG – CasasCuba

Formato: fecha · cambio · archivos · resultado de pruebas (solo lo ejecutado).

## 2026-12-17 · Continuidad
- Creados `PROJECT_STATUS.md`, `ARCHITECTURE.md`, `MODULES.md`, `NEXT_STEPS.md`, `CHANGELOG.md`.
- Copiada la especificación original a `docs/ESPECIFICACION-ORIGINAL.txt`.
- Pruebas: no se ejecutaron (cambio solo documental).
- Pendiente: subir a GitHub y guardar respaldo en Supabase (requiere autorización y credenciales del usuario).

## 2026-12-17 · Ejecución completa de pruebas (sin cambios de código)
- `tests/run-all.sh` → 5 superadas, 2 fallan (`tests/RESULTADOS.txt`):
  - Panel e2e: clic en PUBLICAR interceptado por `#sec-fotos`.
  - SQL seguridad: `column reference "n" is ambiguous` (línea 152 de `tests/seguridad.sql`).

## 2026-12-16 · Fase 2 – logotipo
- Logotipo oficial instalado: `public/img/logo-original.jpg`, `logo.png`, `icono-192.png`, `og-inicio.jpg`.
- Cabecera, ficha, login y pestañas actualizados.
- Pruebas: `npm test` 30/30.

## 2026-12-16 · Fase 2 – esquema SQL (parcial)
- `supabase/schema.sql`: tabla `solicitudes`, vistas `conteo_publico`, `mercado_provincia`, `mercado_municipio`.
- `tests/seguridad.sql`: bloque de fase 2 añadido (contiene el error de variable).
- Pruebas: `schema.sql` aplica sin error en dos ejecuciones; seguridad falla.

## 2026-12-16 · Auditoría y correcciones de fase 1
- Duplicar no copia verificación ni enlaces de fotos.
- Avisos de campos públicos; fechas de creación y actualización.
- CSV protegido contra fórmulas; WhatsApp normalizado a dígitos.
- Sección «Recién publicadas».
- CSP en `/admin/*`.
- Pruebas: mutaciones verificadas (las pruebas detectan la regresión); `tests/RESULTADOS.txt` anterior: 7 superadas.

## Fase 1 (anterior)
- Aplicación completa: catálogo, fichas, panel, galería, WhatsApp, SEO, RLS, documentación.
