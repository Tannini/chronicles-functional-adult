# Changelog — Chronicles of a Functional Adult

Registro de cambios relevantes del proyecto. Se utiliza el formato de [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el estándar de [Versionamiento Semántico](https://semver.org/lang/es/).

## [Sin publicar]

### Pendiente de validación
- Probar sensores físicos, calibración y sensibilidad en Android e iOS.
- Verificar compatibilidad de vibración háptica y reproducción de audio en navegadores móviles.
- Realizar pruebas visuales y de jugabilidad del escenario editado.
- Validar la actualización en GitHub Pages y la compatibilidad de partidas guardadas.

## [6.4.0-beta.1] - 2026-12-28

**Fase 2 — Interactividad e inmersión**

Estado: versión beta, preparada para pruebas. Publicación en GitHub Pages pendiente.

### Añadido
- Control del personaje mediante inclinación del celular, con calibración, sensibilidad ajustable y velocidad progresiva.
- Retroalimentación háptica en interacciones, colisiones y recompensas, según compatibilidad del dispositivo.
- Sonido ambiental dinámico según la ubicación del personaje y efectos de pisadas, refrigeración, escáner e interacciones.
- Sección Escenario en el editor privado: creación, desplazamiento, rotación, duplicación y eliminación de mobiliario.
- Edición de dimensiones, nombres y colores de estantes; incorporación de góndolas, refrigeradores, exhibidores, cajas y paredes interiores.
- Personalización del piso, posición inicial del personaje y punto de interacción de caja.
- Deshacer cambios y previsualizar el escenario antes de exportar.
- Validación de superposición de mobiliario y accesibilidad de elementos del mapa.

### Cambiado
- Integración del mobiliario editable con el sistema de colisiones y la distribución de pasillos.
- Adaptación de la exportación del editor para incluir la configuración del escenario en el jugador.

### Compatibilidad
- Se conservan los controles tradicionales, las 26 compras y sus imágenes, personajes, misiones, inventario y sistema de guardado de la versión base.
- Se mantienen las dimensiones del mapa de 32 × 23 casillas y la estética pixel art.
- La disponibilidad de sensores, vibración y audio depende del dispositivo, navegador y permisos.

### Validación realizada
- Pruebas automatizadas de lógica, sintaxis y eventos de orientación simulados.
- Comprobación de conservación de las 26 compras, rechazo de muebles superpuestos y recorrido por pasillos modificados.
- Comprobación de pausa del movimiento durante diálogos.
- Pendientes las pruebas físicas y visuales indicadas en Sin publicar.

## [6.3.0] - Fecha no documentada

**Fase 1 — Desarrollo funcional (versión base)**

Versión anteriormente identificada como V6.3. Base del desarrollo de la fase 2.

### Funcionalidades existentes
- Escenario de supermercado, personajes, misiones, inventario y sistema de guardado.
- 26 compras con imágenes asociadas.
- Desplazamiento por teclado, botones direccionales y selección de destino en el mapa.
- Editor privado con edición de marcadores y exportación de datos para el jugador.

### Nota histórica
No se dispone de un registro detallado de los cambios de las versiones anteriores a V6.3. No se asignan fechas ni funcionalidades específicas a esas versiones sin documentación verificable.

---

## Convenciones de mantenimiento

- **MAJOR (X.0.0):** cambios incompatibles con versiones anteriores.
- **MINOR (X.Y.0):** funcionalidades nuevas compatibles.
- **PATCH (X.Y.Z):** correcciones compatibles.
- **alpha / beta / rc:** versiones preliminares de desarrollo, pruebas y candidatas a publicación.
- Registrar cada cambio bajo Añadido, Cambiado, Obsoleto, Eliminado, Corregido o Seguridad, según corresponda.
- Mantener las versiones en orden cronológico inverso y usar fechas ISO (AAAA-MM-DD).
- Tras validar la beta, registrar la versión estable 6.4.0 con su fecha efectiva de publicación.
