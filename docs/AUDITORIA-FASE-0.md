# Auditoría — Fase 0 (consolidación CasasCuba)

Fecha: 2026-12-20. Rama de trabajo: `fase-0-auditoria`. No se ha modificado `main` ni el repositorio `CasasCuba-`.

## 1. Repositorios

| Repositorio | Estado | Uso |
|---|---|---|
| `revanaiintelligence-ai/CasasCuba` (principal) | `main` solo tiene `index.html` (redirección a Wix), `README.md` y `_redirects` (proxy a Wix, Netlify). | **Repositorio de trabajo.** |
| `revanaiintelligence-ai/CasasCuba-` (catálogo) | 49 archivos: catálogo completo, panel, Supabase, funciones, tests, documentación. Su `main` se despliega hoy en Cloudflare Workers. | **Fuente histórica.** No se toca hasta validar la integración. |

Nota: `CasasCuba-` ya no está intacto. Desde esta sesión se le añadieron cambios en `main` (despliegue con GitHub Actions, PWA, icono nuevo). Eso queda registrado aquí para que no se pierda la trazabilidad.

## 2. Sitio Wix (referencia)

URL: https://headless-skfokzfxpyd-revanaiintelligenc-1412.wix-site-host.com/

Páginas detectadas (por resumen de la web pública):

- Inicio — hero, enfoque en tres puntos, sistema de verificación en cuatro niveles, llamadas a la acción para vendedores y compradores.
- Ver catálogo, Vender mi propiedad, Verificación, Criterio inmobiliario, Sobre nosotros, Contacto, Blog.
- Contactos: dos números de WhatsApp de agentes (Rolando y Yanela).

Pendiente de recuperar (no accesible desde esta sesión):

- Textos literales de cada página.
- Imágenes y logotipos originales.
- Diseño exacto (colores, tipografías, distribución). Se necesitan capturas de cada página.
- Blog: 20 artículos en español y 20 en inglés. No recuperados.
- Formularios de Wix (campos y destino actual).

## 3. Catálogo actual (`CasasCuba-`)

Rutas: `/`, `/p/:ref`, `/propiedad/:ref`, `/sitemap.xml`, `/robots.txt`, `/config.js`, `/admin/`.

Funcionalidades: listado con búsqueda, filtros y orden; fichas con galería, precios sin conversión, niveles de verificación (solo administrador), WhatsApp de representantes; SEO de fichas con datos estructurados; panel de administración con login Supabase; PWA instalable.

Base de datos (Supabase, RLS activo): `admins`, `representantes`, `propiedades`, `fotos`, `ubicaciones`, `config`, `solicitudes`; vistas públicas `ubicaciones_publicas`, `conteo_publico`, `mercado_provincia`, `mercado_municipio`.

Pruebas: 30 pruebas unitarias (`npm test`) y pruebas de extremo a extremo y de seguridad SQL (`tests/`).

## 4. Código reutilizable

- `lib/ficha.mjs`, `lib/data.mjs`: render de fichas y acceso a datos. Se reutilizan tal cual.
- `netlify/functions/*.mjs`: lógica de fichas, sitemap, robots y configuración. Ya usadas desde `src/worker.mjs` en Cloudflare.
- `public/js/catalogo.js`, `shared.js`, `admin.js`: catálogo y panel.
- `supabase/schema.sql`: esquema completo, aplicado en el proyecto real.

## 5. Duplicaciones y riesgos

1. **Dos sitios en la raíz.** `index.html` de Wix (redirección) y el del catálogo chocan. La solución propuesta es que la portada nueva sea `/` y el catálogo pase a `/catalogo/`.
2. **Dos repositorios con el mismo catálogo.** Mientras `CasasCuba-` sea la fuente en producción, cualquier cambio en `CasasCuba` debe copiarse a mano o hay que cambiar el despliegue. Riesgo de divergencia.
3. **Despliegue.** Cloudflare Worker `casascuba` se despliega desde `CasasCuba-`. Al mover el código, habrá que reconfigurar el despliegue sin romper la web activa.
4. **Netlify.** Los sitios `casacuba911` y `casascuba-catalogo` siguen existiendo sin despliegues. El `_redirects` de `CasasCuba` apunta a Wix; no se usa mientras no haya Netlify activo.
5. **Visibilidad.** `CasasCuba-` es público. Está pendiente pasarlo a privado desde GitHub (lo hace el propietario).
6. **Contenido perdido.** Sin acceso a Wix, el contenido se recupera solo con capturas o copia manual del propietario.
7. **Documentación.** Los documentos de `CasasCuba-` describen el catálogo, no la web completa. Hay que actualizarlos al consolidar.

## 6. Plan técnico propuesto

- **Fase 1 (consolidación):** copiar el código del catálogo a `CasasCuba` en una rama, con la misma estructura, sin tocar `main`. Mantener las rutas `/p/` y `/propiedad/`.
- **Fase 2 (diseño y navegación):** crear la portada `/`, el menú de escritorio y la barra inferior del móvil.
- **Fase 3 (inicio):** reconstruir la portada con textos e imágenes recuperados.
- **Fase 4 (catálogo):** mover el catálogo a `/catalogo/` y validar búsqueda, filtros, fichas, imágenes y contactos.
- **Fase 5 (nosotros y blog):** recuperar contenido y los 40 artículos.
- **Fase 6 (administración):** módulo de identidad visual y contenido, campañas, vista previa y publicación.
- **Fase 7 (validación):** escritorio, Android, español e inglés, formularios, RLS y ausencia de dependencias de Wix.

## 7. Decisiones pendientes

1. ¿Cuándo cambia el despliegue de Cloudflare de `CasasCuba-` a `CasasCuba`?
2. ¿Quién recupera el contenido de Wix (textos, imágenes, blog)? Hace falta acceso o capturas.
3. ¿Se mantiene el dominio `workers.dev` o se compra un dominio propio?
4. ¿Qué se hace con `casacuba911` y `casascuba-catalogo` en Netlify?
