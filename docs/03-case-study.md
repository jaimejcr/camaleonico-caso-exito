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

### Milestone actual
- M4 — Preparación del clon en LocalWP

### Checklist operativa de clonación a LocalWP
1. Exportar la base de datos desde producción
2. Obtener una copia de `wp-content`
3. Crear el sitio destino en LocalWP
4. Importar base de datos y archivos
5. Ajustar `wp-config` si aplica
6. Ejecutar search-replace del dominio de producción al dominio local
7. Verificar carga de medios, enlaces internos y páginas clave
8. Confirmar funcionamiento de plugins críticos
9. Bloquear indexación local
10. Verificar que el clon reproduce producción con fidelidad suficiente antes de optimizar

## 5. Acciones ejecutadas
- Inventario inicial de WordPress en producción
- Revisión de plugins activos y configuración relevante
- Revisión de LiteSpeed Cache y Yoast SEO
- Baseline móvil de Home y Servicios
- Auditoría rápida y backlog priorizado

## 6. Resultados obtenidos
Pendiente de ejecución de mejoras.

## 7. Stack y herramientas utilizadas
- WordPress
- Betheme
- Dinahosting
- LocalWP
- Git / GitHub
- PageSpeed Insights
- LiteSpeed Cache
- Yoast SEO

## 8. Evidencias y enlaces
- Producción: `https://camaleonicodigital.es/`
- Repositorio: `https://github.com/jaimejcr/camaleonico-caso-exito`

## 9. Lecciones aprendidas y próximos pasos
### Lecciones aprendidas
- El “antes” debe documentarse antes de tocar el sitio
- La baseline y el backlog dan contexto real a cualquier optimización
- El repositorio aporta valor cuando refleja decisiones y método, no solo resultados

### Próximos pasos
- Preparar clon funcional en LocalWP
- Verificar paridad con producción
- Iniciar pruebas controladas de optimización
