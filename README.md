# Café Tecnológico Studio para Windows

Aplicación de escritorio que reúne herramientas de texto a voz, creación de audiolibros, grabación, edición y procesamiento de audio, mezcla musical y creación de videos con fotografías.

> **Versión de referencia de este README:** 0.9.7 (Fases 23 y 24). Actualiza este número cuando publiques una versión posterior.

## Funciones principales

- **Texto a voz:** generación mediante Gemini y voces locales de Windows SAPI.
- **Editor de guiones y audiolibros:** narradores, personajes, expresiones, pausas, efectos de sonido y ambientes.
- **Mezclador de audio:** control de voz y música, fundidos, repetición, atenuación automática de música y montaje de pistas.
- **Grabadora:** selección de dispositivo de entrada, cuenta atrás, grabación, pausa, reanudación, temporizador, escucha y exportación.
- **Voz y ecualizador:** efectos de voz y perfiles de ecualización con previsualización y exportación.
- **Biblioteca de sonidos:** organización de efectos, ambientes, música y archivos propios.
- **Editor de video:** creación de videos MP4 a partir de fotografías, formatos horizontal/vertical/cuadrado, rótulos, animaciones, transiciones y audio.
- **Herramientas Gemini:** descripciones de imágenes y asistencia para tareas compatibles.
- **Proyectos:** guardado y recuperación de ajustes y trabajos mediante archivos de proyecto.

Las funciones disponibles pueden variar según la versión instalada, las dependencias y los servicios externos configurados. Consulta el registro de cambios de cada versión.

## Requisitos

- Windows 10 o Windows 11 de 64 bits.
- Los componentes de ejecución que prepara el instalador incluido en la distribución.
- FFmpeg y FFprobe compatibles con las operaciones multimedia de la versión instalada.
- Conexión a Internet y una clave API de Google Gemini para las funciones que utilizan Gemini.
- Un dispositivo de entrada de audio para grabar desde un micrófono.

La aplicación puede incluir archivos y herramientas auxiliares dentro de su distribución. No elimines la carpeta `tools` ni los recursos de `app/resources` cuando formen parte del paquete publicado.

## Instalación y ejecución

1. Descarga el archivo ZIP de la versión que quieras utilizar.
2. Descomprímelo completamente en una carpeta propia. No ejecutes la aplicación directamente desde el ZIP.
3. Ejecuta `preparar_entorno.bat` y sigue las indicaciones.
4. Cuando finalice la preparación, ejecuta `iniciar.bat`.
5. Configura tu clave de Gemini dentro de la aplicación únicamente cuando vayas a utilizar funciones que la necesiten.

Conserva la carpeta de cada versión hasta comprobar que la nueva funciona correctamente. No mezcles archivos de versiones diferentes.

## Accesibilidad

El proyecto procura facilitar el uso mediante teclado y lectores de pantalla, especialmente NVDA. Se están incorporando nombres accesibles, estados, mensajes de progreso y controles de operación. La compatibilidad debe validarse en cada versión con NVDA y con las versiones de Windows admitidas; no se debe asumir que todas las pantallas ya han superado una auditoría completa.

## Privacidad y seguridad

- No publiques claves API, contraseñas, tokens ni archivos `.env`.
- No subas grabaciones, proyectos personales, transcripciones ni archivos multimedia privados.
- Las funciones Gemini transmiten a Google el texto, audio o las imágenes que se envían para procesarlos. Revisa el contenido antes de enviarlo.
- Utiliza únicamente archivos multimedia que tengas derecho a usar y distribuir.

## Repositorios Android de referencia

Este proyecto Windows toma como referencia funcional los siguientes proyectos Android:

- [Café Tecnológico Convertidor](https://github.com/dioniciotrinidad93-cell/cafe-tecnologico-convertidor)
- [Estudio Café Tecnológico](https://github.com/dioniciotrinidad93-cell/estudio-cafe-tecnologico)

La adaptación a Windows no implica que todos los módulos de Android estén trasladados. Consulta la documentación y el registro de cambios para conocer el estado real de cada función.

## Reportar problemas

Al informar un error, incluye:

- Versión exacta de Café Tecnológico Studio.
- Versión de Windows y de Python, si aparece en el registro.
- Operación que estabas realizando y pasos para reproducirla.
- Mensaje de error y traceback completo, si existe.

Antes de compartir un registro, elimina claves API, nombres de usuario, rutas privadas y cualquier dato personal.

## Licencia y componentes de terceros

El archivo `LICENSE` incluido es una **plantilla MIT pendiente de completar y confirmar**. No publiques el repositorio bajo esa licencia hasta verificar que tienes derechos para licenciar todo el código que estás incluyendo y sustituir el titular de derechos indicado en la plantilla.

El repositorio Android Estudio publica su código bajo MIT. El repositorio Android Convertidor no muestra un archivo `LICENSE` en su raíz; por ello no debe suponerse que su código puede redistribuirse o relicenciarse sin autorización del titular. Los recursos multimedia y dependencias de terceros pueden tener licencias distintas. Lee `LICENCIA_Y_ATRIBUCIONES.md` antes de publicar una copia del programa o sus recursos.
