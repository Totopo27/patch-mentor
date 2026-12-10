# Patch Mentor

[![Manual: leer en línea](https://img.shields.io/badge/Manual-Leer_en_l%C3%ADnea-BBAAFF)](https://patch-mentor.pajarobobo.xyz/)
[![Diagrama: voz analógica](https://img.shields.io/badge/Diagrama-Voz_anal%C3%B3gica-F3B66B)](https://patch-mentor.pajarobobo.xyz/diagrams/01-ruta-audio-monovoz.html)
[![Atlas: consultar patches](https://img.shields.io/badge/Atlas-Consultar_patches-73D5C1)](https://patch-mentor.pajarobobo.xyz/07-atlas-de-patches/02-atlas-patches-maestros/)

Patch Mentor es un manual en español para aprender a construir y leer patches de síntesis modular. Parte de una voz Eurorack y sigue sus conexiones: de dónde sale el sonido, qué señal cambia su timbre y cuál determina cuándo se oye. Los capítulos de afinación y sistemas híbridos llevan esa lectura a otras tareas, como usar una escala microtonal o controlar el modular desde un DAW.

## Dos cables, una nota

[![Detalle de una voz del manual: el filtro entrega audio al VCA y la envolvente llega a su entrada de control. La salida del VCA va al módulo XOH.](docs/dos-cables-una-nota.svg)](https://patch-mentor.pajarobobo.xyz/diagrams/01-ruta-audio-monovoz.html)

El oscilador sigue sonando entre una nota y la siguiente. ¿Por qué se oye silencio? En esta voz, el audio pasa por un *wavefolder* y un filtro antes de llegar al amplificador controlado por voltaje (VCA). Una envolvente llega por otro cable y regula su ganancia. Cuando la envolvente vuelve a cero, el VCA puede quedar cerrado aunque siga llegando audio del filtro.

En el [diagrama interactivo de la voz analógica](https://patch-mentor.pajarobobo.xyz/diagrams/01-ruta-audio-monovoz.html), busca **Dual VCA**. Si sigues sus cables hacia atrás, uno te lleva a **Stereo VCF (QPAS)** y el otro a **VCA Envelope**. La portada recoge ese detalle; el diagrama completo incluye también el control de afinación y la modulación del filtro.

## Por dónde entrar al manual

| Si quieres… | Lectura |
|---|---|
| Distinguir audio, voltaje de control y señales de disparo | [Taxonomía de señales](https://patch-mentor.pajarobobo.xyz/00-prologo/02-taxonomia-senales/) |
| Usar una afinación propia en el modular | [Cuantización microtonal con µTune y archivos Scala](https://patch-mentor.pajarobobo.xyz/04-microtonalidad/04-cuantizacion-hardware-utune-tablas-scala/) |
| Conectar el instrumento con tu sesión de trabajo | [Integración con Ableton Live y Reaper](https://patch-mentor.pajarobobo.xyz/05-sistemas-hibridos/04-integracion-daw-live-reaper/) |

El [manual completo](https://patch-mentor.pajarobobo.xyz/) se lee en el navegador. En este repositorio están los [capítulos en Markdown](book/src/content/docs/), los [diagramas y sus archivos de datos](book/public/diagrams/) y las [referencias bibliográficas](book/src/content/docs/apendices/referencias-bibliograficas.md).
