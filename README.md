# Chronicles of a Functional Adult

RPG de aventura cotidiana ambientado en un supermercado, donde el jugador explora, realiza compras, conversa con personajes, completa misiones y obtiene recompensas.

**Componente:** jugador público  
**Versión de desarrollo actual:** 6.4.0-beta.1  
**Estado:** beta publicada en GitHub Pages, según confirmación del usuario.  
**Fase:** 2 — Interactividad e inmersión.

## Jugar

Abre [Chronicles of a Functional Adult](https://tannini.github.io/chronicles-functional-adult/) desde un navegador en computador, teléfono o tablet.

- Desplázate mediante el teclado, las flechas táctiles o tocando un destino del mapa.
- En un celular compatible, activa **Movimiento**, autoriza los sensores si se solicita y mantén el dispositivo en una posición cómoda para calibrarlo. Inclínalo para desplazarte.
- Activa **Sonido** para escuchar el ambiente y los efectos.
- En **Controles**, ajusta sensibilidad, zona neutra, calibración, vibración y volumen.
- Completa los objetivos de la misión, explora, interactúa con los personajes y reúne recompensas.

La vibración y los sensores pueden no estar disponibles en todos los navegadores. Usa los controles tradicionales si el dispositivo no es compatible.

## Estructura del repositorio

```text
chronicles-functional-adult/
├── index.html       # Jugador web exportado por el editor
├── mission.json      # Configuración, contenido y plano de la misión
├── README.md         # Este documento
└── CHANGELOG.md      # Historial de cambios del jugador
```

El editor privado no forma parte de este repositorio. No incluyas respaldos, credenciales ni archivos de proyecto de desarrollo aquí.

## Actualizar el jugador

1. Respalda la versión publicada o conserva su commit en Git.
2. Edita la aventura desde el editor privado y previsualiza el resultado.
3. Utiliza **Publicar en GitHub** en el editor V6.5.0-beta.1 para preparar `index.html` y `mission.json` con la misma revisión.
4. Sube ambos archivos juntos a la carpeta de origen de GitHub Pages y confirma manualmente el commit.
5. Espera el despliegue. Abre el enlace del juego y verifica la versión, la misión, el escenario y los controles.
6. Actualiza el [CHANGELOG](CHANGELOG.md) si hay cambios relevantes del jugador.

El alojamiento utiliza GitHub Pages. Para comprobar el control por sensores, prueba desde la URL HTTPS publicada, no únicamente desde un archivo local.

## Guardado de partidas

El progreso y el inventario se guardan localmente en el navegador. No existe sincronización automática de partidas entre dispositivos. Antes de borrar datos del navegador o cambiar de equipo, usa la función de respaldo de partida y conserva el archivo para recuperarla.

No confundas un respaldo de partida del jugador con un proyecto editable del editor.

## Versionamiento

Se usa [SemVer](https://semver.org/lang/es/). El jugador y el editor evolucionan de manera independiente: la versión del editor V6.5.0-beta.1 sigue exportando el motor del jugador V6.4. La revisión de una misión exportada identifica sus datos, no constituye por sí sola una nueva versión del motor.

Consulta [CHANGELOG.md](CHANGELOG.md) para conocer las funcionalidades incorporadas y las validaciones pendientes.

## Estado de pruebas

Se han realizado pruebas automatizadas de lógica y orientación simulada. Quedan pendientes pruebas con sensores físicos en Android e iOS, compatibilidad háptica y sonora, revisión visual completa y comprobaciones de partidas guardadas tras las actualizaciones.
