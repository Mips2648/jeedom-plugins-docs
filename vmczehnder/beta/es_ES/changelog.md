---
layout: default
title: Registro de cambios de VMC (Zehnder/Storkair)
lang: es_ES
pluginId: vmczehnder
---

# Registro de cambios

## 2027-01-01

- Nuevo widget para el panel de control, las vistas y los diseños: velocidad actual y selección de velocidad, modo automático, impulso y selección de ventiladores activos (con una caja), esquema de los flujos de aire con el rendimiento del intercambiador, ventiladores, estado de la conexión y de los filtros. Los controles ocultos no aparecen aquí.
- Se ha añadido la posibilidad de conectar una unidad CCEase o ComfoSense al Pi mediante un segundo adaptador, para poder utilizarla al mismo tiempo que Jeedom (véase la documentación)
- Se ha añadido el comando *Temperatura de la caja*, si hay una caja configurada
- Se añaden controles para el modo automático o manual, el modo «boost» y la selección de los ventiladores activos (soplado y extracción, solo soplado o solo extracción), junto con su estado, si hay una caja conectada al Pi (véase la documentación)
- Ajuste automático de la hora del reloj de la caja CCEase
- Los puertos serie se identifican ahora mediante el conector USB utilizado en la Pi, que no cambia tras un reinicio, a diferencia de los puertos `/dev/ttyUSB...`. Los dispositivos existentes se adaptan automáticamente al actualizar el servicio.
- El complemento detecta que hay una nueva versión del servicio disponible y lo indica en el centro de mensajes, en la página de estado y en la página del equipo
- Simplificación de la página del equipo: un único botón para instalar o actualizar el servicio, y otro para aplicar la configuración y reiniciarlo
- Es necesario actualizar el servicio mediante el botón **Actualizar el servicio** para poder disfrutar de esta versión
- El comando *Conectado* ahora tiene en cuenta el sistema de ventilación mecánica controlada (VMC): pasa a 0 si el VMC deja de responder al servicio, y tanto la página del equipo como la página de estado lo indican.
- Sin una caja conectada al Pi, los cambios de velocidad y de temperatura de confort se tienen en cuenta y se muestran mucho más rápido
- El servicio se detiene y se desinstala del Pi al eliminar el dispositivo o al desinstalar el complemento.
- Se ha corregido un error del servicio que podía impedir que se volviera a conectar a MQTT tras una interrupción prolongada del broker.
- Tras una interrupción de MQTT, el servicio publica los valores actuales y ya no todos los del periodo de interrupción
- La configuración del puerto serie ya no se pierde al guardar los datos del equipo si no se detecta el adaptador
- La página del equipo espera la respuesta del servicio antes de mostrar los nuevos valores tras recargar la configuración o reiniciar el contador de los filtros
- La actualización del servicio elimina ahora del pi los archivos de las versiones anteriores
- Registro del servicio más útil: se registran los cambios (velocidad, temperatura de confort, modo verano del bypass, filtros...) independientemente de su origen, así como las paradas, los errores y un resumen cada 6 horas. El nivel *debug* del complemento también se aplica al servicio, tras hacer clic en **Aplicar la configuración y reiniciar**
- Correcciones menores
- La página de configuración del complemento ahora está reservada a los administradores
- Se requiere Debian 12
- Compatible con Debian 13
- Actualización de dependencias

## 2026-06-12

- Implantación de un nuevo flujo de trabajo para la documentación

## 2026-05-12

- Actualización de dependencias
- Se requiere Jeedom v4.5

## 2025-04-18

- Se ha corregido un error en la reconfiguración del servicio que, en algunos casos, no funcionaba.
- Adaptación del ID de cliente MQTT al formato «zehnder2mqtt-[ID aleatorio]» para facilitar la monitorización

## 2024-12-25

- Actualización de dependencias
- Actualización del icono
- Se requiere Jeedom v4.4

## 2024-09-16

- Actualización de dependencias
- Traducción del complemento al inglés, alemán, español, italiano y portugués
- Se requiere como mínimo la versión Debian 11

## 2024-06-01

- Compatibilidad del servicio remoto con Debian 12
- Actualización de dependencias

## 2023-10-03

- Se ha corregido un posible problema que se producía al instalar las dependencias
- Se ha corregido un posible problema al conectarse al broker MQTT sin nombre de usuario ni contraseña

## 2023-09-30

- Reescritura completa del complemento, que ahora se basa en MQTT para las comunicaciones entre Jeedom y la Pi remota conectada al sistema de ventilación mecánica controlada (VMC).
- Actualización de la página con la lista de equipos
- Mejoras en los campos de contraseña
- Actualización de la gestión de dependencias v4.2
- Compatibilidad con Jeedom v4.4

> **Importante**
>
> El complemento y el demonio remoto requieren, como mínimo, Debian Buster para funcionar, lo que incluye, por tanto, la Pi remota conectada a la VMC.
>
> El complemento requiere una instalación operativa del complemento «MQTT Manager (MQTT2)»; si aún no lo tienes instalado en tu sistema, se instalará automáticamente con la actualización, pero deberás completar su configuración (consulta la documentación de *MQTT Manager*).

## 2022-10-17

- Actualización de la presentación de los comandos para Jeedom v4.3

## 2021-02-06

- Nueva presentación de la lista de objetos
- Mejora del diseño de la configuración de los equipos y los controles

## 2020-06-18

- Se ha corregido un error en la instalación del demonio
- Rediseño de las páginas de configuración con vistas a futuras actualizaciones, para permitir la modificación de las configuraciones del sistema de ventilación mecánica controlada (VMC).

## 2020-01-29

- Mejora de la conexión con el demonio remoto
- Corrección del mensaje de error en caso de error de conexión

## 2019-08-03

- Actualizaciones en preparación para la compatibilidad con Jeedom v4 y PHP 7.3
- Uso de un demonio específico del complemento en lugar del demonio genérico para evitar efectos no deseados con otros complementos

## 2019-03-19

- Se añade el tiempo de retardo configurado (visible en la pestaña de configuración de tu VMC)
- Incorporación de contadores de consumo (disponibles como comandos de información y visibles en la pestaña de configuración de tu sistema de ventilación mecánica controlada)
- Se ha añadido una acción para reiniciar el contador de los filtros (en la pestaña de configuración de tu sistema de ventilación mecánica controlada)
- Se ha añadido el comando filterError (binario) para indicar que hay que limpiar o sustituir los filtros
- Adaptación del diseño de la pantalla del equipo para que se ajuste a Jeedom v3.3

## 2019-03-15

- Incorporación de la gestión de dependencias locales
- Sincronización con el sistema de ventilación mecánica controlada cada minuto en lugar de cada 5 minutos
- Mejora en la gestión del demonio
- Se ha añadido la recuperación de los registros del demonio remoto (cada 5 minutos)
- Se ha añadido la actualización automática del demonio remoto tras la actualización del complemento
- Incorporación de la gestión de Socat en la Pi remota (para conectar el módulo CCEase/comfoSense)

## 2019-03-02

- Reducción del uso de la CPU por parte del demonio remoto

## 2019-02-25

Primera versión estable

# Documentación

[Ver la documentación]({{site.baseurl}}/{{page.pluginId}})
