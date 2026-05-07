# Camaleónico Digital — Caso de éxito

## 1. Ficha resumen
- Tipo de proyecto: Web corporativa
- Rol: Web Ecosystem Manager / WordPress Performance & SEO Technical Specialist
- Periodo: 2026
- Objetivo principal: Optimización de rendimiento, SEO técnico y medición
- Resultado clave: Pendiente de ejecución

## 2. Contexto y objetivos
Proyecto de optimización sobre `camaleonicodigital.es` para convertirlo en un caso de éxito demostrable orientado a portfolio y reclutadores.

### Objetivos
- Mejorar rendimiento móvil
- Corregir problemas de SEO técnico e higiene de indexación
- Documentar el proceso con metodología profesional
- Construir una comparativa clara antes/después

## 3. Diagnóstico inicial

### Stack detectado
- WordPress
- Betheme
- Dinahosting
- LiteSpeed Cache
- Yoast SEO
- HubSpot
- Hydra Booking
- Slider Revolution
- Social Chat
- GTranslate
- Contact Form 7

### Hallazgos iniciales
- Tema padre activo sin child theme
- Yoast con configuración incompleta
- LiteSpeed con caché no operativa según advertencia
- Páginas residuales o duplicadas detectadas
- Baseline móvil con problemas claros de LCP y TBT

### Baseline inicial
#### Home Mobile
- Performance: `56`
- Accesibilidad: `74`
- Best Practices: `96`
- SEO: `100`
- FCP: `3,8 s`
- LCP: `10,2 s`
- TBT: `210 ms`
- CLS: `0`
- Speed Index: `8,4 s`

#### Servicios Mobile
- Performance: `38`
- Accesibilidad: `81`
- Best Practices: `96`
- SEO: `92`
- FCP: `4,3 s`
- LCP: `5,4 s`
- TBT: `1210 ms`
- CLS: `0`
- Speed Index: `15,5 s`

## 4. Plan de acción

### Milestones cerrados
- M1 — Repo mínimo + documentación base
- M2 — Baseline mínima oficial
- M3 — Auditoría rápida + backlog priorizado
- M4 — Clonado de producción a LocalWP

### Milestone siguiente
- M5 — Primer bloque de optimización local

### Checklist operativa de clonación a LocalWP
1. Exportar la base de datos desde producción
2. Obtener una copia de `wp-content`
3. Crear el sitio destino en LocalWP
4. Importar base de datos y archivos
5. Ejecutar search-replace del dominio de producción al dominio local
6. Bloquear indexación local
7. Verificar carga de medios, enlaces internos y páginas clave
8. Confirmar funcionamiento de plugins críticos
9. Validar paridad funcional con producción antes de optimizar

## 5. Acciones ejecutadas
- Inventario inicial de WordPress en producción
- Revisión de plugins activos y configuración relevante
- Revisión de LiteSpeed Cache y Yoast SEO
- Baseline móvil de Home y Servicios
- Auditoría rápida y backlog priorizado
- Exportación de base de datos de producción
- Descarga de `wp-content` por FTPS
- Creación de sitio local en LocalWP
- Sustitución del `wp-content` local por el de producción
- Detección de incidencia en el dump SQL
- Limpieza del dump para eliminar instrucciones `CREATE DATABASE` y `USE`
- Reimportación correcta en la base local
- Search-replace de dominio y regeneración de enlaces permanentes
- Validación funcional de Home y Servicios en local

### Incidencia relevante durante la clonación
La primera importación del dump SQL no cargó la base de datos real del sitio.  
El clon local intentaba usar `twentytwentyfive`, mientras que los archivos del sitio contenían `betheme`.

#### Causa raíz
El dump SQL incluía instrucciones de base de datos no aptas para importación directa en LocalWP:
- `CREATE DATABASE IF NOT EXISTS ...`
- `USE ...`

Eso provocaba que el import intentara trabajar sobre otra base distinta a la del entorno local.

#### Corrección aplicada
- inspección del SQL
- creación de una versión limpia del dump
- reset de la base local
- import del dump corregido
- actualización de `home` y `siteurl`
- validación posterior con WP-CLI

## 6. Resultados obtenidos
### Resultado del milestone M4
- clon local funcional
- Home local carga: sí
- Servicios local carga: sí
- Imágenes principales cargan: sí
- Redirección a producción: no
- Errores visibles: ninguno
- Diferencias claras respecto a producción: ninguna

## 7. Stack y herramientas utilizadas
- WordPress
- Betheme
- Dinahosting
- LocalWP
- Git / GitHub
- PageSpeed Insights
- LiteSpeed Cache
- Yoast SEO
- WP-CLI
- FileZilla / FTPS

## 8. Evidencias y enlaces
- Producción: `https://camaleonicodigital.es/`
- Repositorio: `https://github.com/jaimejcr/camaleonico-caso-exito`

## 9. Lecciones aprendidas y próximos pasos
### Lecciones aprendidas
- El “antes” debe documentarse antes de tocar el sitio
- La baseline y el backlog dan contexto real a cualquier optimización
- El repositorio aporta valor cuando refleja decisiones y método, no solo resultados
- Un dump SQL exportado desde hosting puede requerir limpieza antes de importarlo en LocalWP

### Próximos pasos
- Identificar el elemento LCP real de la home
- Identificar qué scripts/terceros disparan el TBT en servicios
- Preparar el primer bloque de optimización local
