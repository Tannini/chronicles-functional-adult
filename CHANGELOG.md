# Changelog — Chronicles of a Functional Adult | Jugador

Registro de cambios del jugador público. Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y [Versionamiento Semántico](https://semver.org/lang/es/).

El editor privado mantiene su propio historial. Las fechas corresponden al registro de desarrollo, no necesariamente a la publicación.

## [Sin publicar]

### Pendiente de validación
- Probar la inclinación, calibración y sensibilidad con sensores físicos en Android e iOS.
- Comprobar la vibración háptica y la reproducción de sonido en navegadores móviles compatibles.
- Revisar visualmente los escenarios personalizados y su jugabilidad.
- Verificar la conservación de partidas guardadas después de las actualizaciones y del cambio de escenario.

## [6.4.0-beta.1] - 2026-12-28

**Fase 2 — Interactividad e inmersión**

Estado: beta. El usuario confirmó que el jugador se cargó correctamente en GitHub Pages; las pruebas físicas y visuales siguen pendientes.

### Añadido
- Control de movimiento por inclinación del celular, con calibración de la posición neutra, sensibilidad configurable y velocidad progresiva.
- Vibración háptica al interactuar, colisionar con obstáculos y conseguir recompensas, según la compatibilidad del dispositivo.
- Ambiente sonoro dinámico según la ubicación del personaje: pisadas, refrigeración, escáner de cajas y señales de interacción.
- Menú de controles para calibración, sensibilidad, zona neutra, vibración y volumen.
- Lectura de planos personalizados exportados por el editor, incluyendo mobiliario, obstáculos, acabado del piso, punto de inicio y punto de interacción de caja.

### Cambiado
- El sistema de colisiones y recorrido utiliza el plano físico de la misión en lugar de depender exclusivamente de la distribución original.
- El movimiento por sensores se integra con el teclado, los controles táctiles y la navegación al tocar el mapa; se detiene durante los diálogos.

### Compatibilidad
- Se mantienen las 26 compras y sus imágenes de la misión base, personajes, misiones, inventario y sistema de guardado.
- Se conserva el mapa de 32 × 23 casillas y la estética pixel art.
- Los sensores, el audio y la vibración dependen del dispositivo, navegador y permisos; existen controles alternativos.

### Validación realizada
- Verificación de sintaxis y pruebas automatizadas de lógica con eventos de orientación simulados.
- Comprobación de navegación, colisiones, pausa durante diálogos y conservación del contenido de la misión base.
- No equivalen a pruebas físicas de teléfonos ni a una revisión visual completa.

## [6.3.0] - Fecha no documentada

**Fase 1 — Desarrollo funcional**

Versión base anteriormente identificada como V6.3.

### Funcionalidades existentes
- Supermercado explorable, personajes, misiones, inventario y guardado local.
- Lista de 26 compras con imágenes asociadas.
- Movimiento mediante teclado, flechas táctiles y selección de destino en el mapa.
- Carga de la misión exportada por el editor.

Las versiones anteriores a V6.3 no se encuentran detalladas en el historial disponible. No se atribuyen fechas ni cambios específicos sin documentación.

---

## Convenciones

- **MAJOR (X.0.0):** cambios incompatibles.
- **MINOR (X.Y.0):** nuevas funcionalidades compatibles.
- **PATCH (X.Y.Z):** correcciones compatibles.
- **alpha / beta / rc:** versiones preliminares.
- Registrar cambios en orden cronológico inverso bajo Añadido, Cambiado, Obsoleto, Eliminado, Corregido o Seguridad.
- Registrar la futura versión estable 6.4.0 cuando se complete la validación y se confirme su publicación.
