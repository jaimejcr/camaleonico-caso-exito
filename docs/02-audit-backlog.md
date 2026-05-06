# Auditoría rápida y backlog priorizado

## Estado del proyecto
- Milestone actual: `M3 — Auditoría rápida + backlog priorizado`
- Estado general: baseline inicial completada
- Entorno de ejecución previsto para cambios: LocalWP
- Producción: `https://camaleonicodigital.es/`

---

## Resumen ejecutivo
La baseline móvil confirma dos problemas principales:

1. **Home:** cuello de botella claro en **LCP**
2. **Servicios:** cuello de botella claro en **TBT**

A nivel técnico, el stack actual muestra señales de:
- sobrecarga por plugins y terceros
- optimización no del todo coherente
- SEO técnico y configuración base incompletos
- ausencia de child theme
- ruido editorial e indexable en páginas del sitio

---

## Baseline de referencia

### Home Mobile
- Performance: `56`
- Accesibilidad: `74`
- Best Practices: `96`
- SEO: `100`
- FCP: `3,8 s`
- LCP: `10,2 s`
- TBT: `210 ms`
- CLS: `0`
- Speed Index: `8,4 s`

### Servicios Mobile
- Performance: `38`
- Accesibilidad: `81`
- Best Practices: `96`
- SEO: `92`
- FCP: `4,3 s`
- LCP: `5,4 s`
- TBT: `1210 ms`
- CLS: `0`
- Speed Index: `15,5 s`

---

## Inventario técnico relevante
- Hosting: Dinahosting
- CMS: WordPress
- Tema activo: Betheme
- Child theme: no
- Permalinks: `/%postname%/`
- Home: `Home Camaleónico`
- Página de entradas: no asignada
- Yoast SEO: asistente inicial incompleto
- LiteSpeed Cache: caché principal aparentemente no operativa
- LiteSpeed CSS: configuración agresiva
- LiteSpeed JS: configuración más conservadora pero con incoherencias
- Páginas residuales/duplicadas detectadas

---

## Top 5 problemas iniciales

### 1. LCP muy alto en Home Mobile (`10,2 s`)
**Impacto:** muy alto  
**Lectura:** el above-the-fold de la home está cargando tarde.  
**Hipótesis:** hero, imagen principal, slider, fuentes o recursos críticos.

### 2. TBT muy alto en Servicios Mobile (`1210 ms`)
**Impacto:** muy alto  
**Lectura:** exceso de trabajo en main thread y probable carga elevada de JS.  
**Hipótesis:** theme, plugins y terceros penalizando esta plantilla.

### 3. LiteSpeed Cache activo pero con advertencia de caché no disponible
**Impacto:** alto  
**Lectura:** existe riesgo de falsa sensación de optimización.  
**Hipótesis:** configuración no alineada con el servidor/stack real.

### 4. Sitio funcionando sobre tema padre Betheme sin child theme
**Impacto:** alto  
**Lectura:** menor mantenibilidad y peor trazabilidad para cambios propios.

### 5. Ruido editorial/SEO por páginas residuales, duplicados y configuración SEO incompleta
**Impacto:** alto  
**Lectura:** hay margen claro de mejora en higiene técnica e indexación.

---

## Prioridades

## P1 — Alta prioridad
- Identificar el elemento LCP real de la home
- Identificar scripts/terceros que disparan TBT en servicios
- Revisar estrategia real de caché/optimización
- Auditar impacto de:
  - Slider Revolution
  - HubSpot
  - GTranslate
  - Social Chat
  - Hydra Booking
- Preparar entorno LocalWP para pruebas seguras
- Revisar páginas residuales/indexables no estratégicas

## P2 — Prioridad media
- Revisar lazy load de imágenes e iframes
- Revisar font-display y carga de fuentes
- Revisar páginas legales y de sistema
- Confirmar uso real de WooCommerce / Tienda / Mi cuenta
- Revisar configuración base de Yoast SEO

## P3 — Prioridad baja
- Ajustes finos de accesibilidad
- Consistencia editorial
- Afinado de metadata secundaria
- Mejoras de UX no críticas para baseline actual

---

## Top 3 quick wins iniciales (hipótesis)
1. Optimizar el elemento LCP de la home y su carga crítica
2. Reducir el coste de JS/terceros en la página de servicios
3. Definir una política de optimización coherente en vez de acumulación de ajustes

---

## Riesgos
- Hacer cambios directos en producción sin validación local
- Optimizar desde el plugin de caché sin entender el stack real
- Mejorar score sintético pero romper layout o funcionalidad
- Mantener páginas residuales indexables que resten calidad al caso

---

## Decisiones operativas ya tomadas
- El “antes” se mide en producción
- Los cambios se validan primero en LocalWP
- El repositorio GitHub documenta el proceso
- No se versiona la instalación WordPress completa
- El código propio solo se añadirá al repo si aporta valor real al caso

---

## Próximo bloque de trabajo
### M4 — Preparación del clon en LocalWP
Antes de tocar producción, habrá que:
1. exportar base de datos
2. copiar `wp-content`
3. montar clon en LocalWP
4. hacer search-replace de dominio
5. bloquear indexación local
6. validar que el clon reproduce correctamente producción

---

## Estado del backlog
- Auditoría rápida: en curso
- Backlog inicial: definido
- Siguiente acción: preparar checklist técnica de clonación a LocalWP
