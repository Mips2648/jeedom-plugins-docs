---
layout: default
title: Documentación de UrbanHello - Remi
lang: es_ES
pluginId: urbanhello
---

# Descripción

Complemento que permite integrar los despertadores conectados UrbanHello Remi

# Versiones compatibles

| Componente | Versión                     |
|-----------|-----------------------------|
| Debian    | Bookworm (12) y Trixie (13)   |
| Jeedom    | >= 4.6                      |

# Instalación

Para utilizar el plugin, debes descargarlo, instalarlo y activarlo como cualquier otro plugin de Jeedom.

# Configuración del complemento

Introduce los datos de acceso de la cuenta de UrbanHello y, a continuación, inicia el demonio. Este crea un dispositivo mediante Remi y recibe los cambios en tiempo real a través de WebSocket. En caso de interrupción de la conexión, intenta volver a conectarse automáticamente.

Se mantiene activa una sincronización periódica cada 15 minutos, incluso cuando el WebSocket está en funcionamiento: recoge el estado completo de los dispositivos, detecta los Remi añadidos a la cuenta y garantiza la recuperación en caso de interrupción del servicio.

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
