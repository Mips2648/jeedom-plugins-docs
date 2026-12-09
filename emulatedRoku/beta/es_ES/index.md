---
layout: default
title: Documentación de Roku
lang: es_ES
pluginId: emulatedRoku
---

# Presentación

El complemento **Emulated Roku** hace que Jeedom aparezca en la red local como uno o varios dispositivos Roku virtuales. Cada equipo de Jeedom corresponde a un dispositivo emulado y dispone de su propio puerto de red. Los comandos recibidos desde el mando a distancia o desde un cliente compatible se transmiten a Jeedom en forma de eventos.

Los dispositivos pueden servir, entre otras cosas, como objetivos para aplicaciones o sistemas capaces de detectar y controlar un dispositivo Roku en la red local. El complemento transmite las pulsaciones recibidas; no transforma los comandos de información en comandos de acción de Jeedom.

# Requisitos previos y compatibilidad

| Componente | Versión                     |
|-----------|-----------------------------|
| Debian    | Bookworm (12) y Trixie (13)   |
| Jeedom    | >= 4.6                      |

El servidor Jeedom y los dispositivos clientes deben poder comunicarse a través de la red local. La detección de un dispositivo también depende de la configuración de la red y del cortafuegos: no deben bloquearse las comunicaciones locales ni la difusión de red necesarias.

# Instalación

1. Desde el Market de Jeedom, instala el complemento **Emulated Roku** y, a continuación, actívalo.
2. En la página de configuración del complemento, inicia la instalación de las dependencias y espera a que su estado sea **OK**. El complemento instala su entorno Python y las bibliotecas necesarias.
3. Comprueba que el demonio del complemento esté en marcha.
4. Crea un dispositivo siguiendo los pasos que se indican a continuación.

Si, tras una actualización, se indica que faltan dependencias o que son incorrectas, vuelve a instalarlas desde la página de configuración del complemento.

# Creación de un dispositivo

1. Abre **Complementos > Multimedia > Emulated Roku** y haz clic en **Añadir**.
2. Introduce un nombre descriptivo para el dispositivo. También puedes definir su elemento principal, sus categorías, su visibilidad y su estado de activación.
3. Comprueba el campo **Puerto**. Al crearlo, el complemento asigna automáticamente el primer puerto disponible a partir de `8060`. Puedes cambiarlo por cualquier puerto comprendido entre `1024` y `65535`, siempre que aún no esté en uso en tu instalación.
4. Registra el equipo. Si está activado y el demonio está en funcionamiento, se inicia el servidor Roku virtual asociado.

Cada dispositivo utiliza un puerto distinto. Para crear varios, basta con añadir un dispositivo. Al desactivar un dispositivo se detiene su servidor; al eliminarlo, también se detiene el servidor correspondiente.

# Comandos y eventos

Los comandos se crean automáticamente al registrar el equipo. Se trata de comandos **Info** que reciben el nombre de la tecla pulsada. Pueden utilizarse como desencadenantes o condiciones en los escenarios de Jeedom.

Los comandos disponibles abarcan las siguientes categorías:

| Familia | Teclas elevadas |
| --- | --- |
| Navegación | Inicio, arriba, abajo, izquierda, derecha, selección, atrás |
| Reproducción | Reproducción/pausa, rebobinado, avance rápido, reproducción instantánea |
| Búsqueda e información | Búsqueda, introducción, borrado, información |
| Mando a distancia | Encontrar el mando a distancia |
| Volumen y alimentación | Subir volumen, bajar volumen, silencio, apagar |
| Canales y entradas | Canal siguiente, canal anterior, sintonizador, HDMI 1 a 4, AV |

# Registro de cambios

[Ver el registro de cambios](./changelog)

# Asistencia

Si tienes algún problema, empieza por leer los últimos temas relacionados con el plugin en [community]({{site.forum}}/tag/plugin-{{page.pluginId}}).

Si, a pesar de todo, no encuentras respuesta a tu pregunta, no dudes en crear un nuevo tema sin olvidar incluir la etiqueta del plugin ([plugin-{{page.pluginId}}]({{site.forum}}/tag/plugin-{{page.pluginId}})).

Como mínimo, habrá que presentar:

- una captura de pantalla de la página de estado de Jeedom
- una captura de pantalla de la página de configuración del complemento
- Todos los registros disponibles del complemento, con nivel *INFO*, pegados en un `Texto preformateado` (botón `</>` en la comunidad), ¡sin archivos!
- según el caso, una captura de pantalla del error que se ha producido, una captura de pantalla de la configuración que da problemas...
