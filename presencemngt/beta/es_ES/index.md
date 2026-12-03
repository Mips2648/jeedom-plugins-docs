---
layout: default
title: Documentación sobre gestión de presencia
lang: es_ES
pluginId: presencemngt
---

# Descripción

El complemento **Gestión de presencia** permite calcular la presencia de una persona o un objeto a partir de varias condiciones de Jeedom. Cada dispositivo representa una presencia independiente y muestra tres estados: el número de condiciones cumplidas, la presencia inmediata y la presencia confirmada.

La «presencia inmediata» se utiliza para acciones que pueden activarse en cuanto se detecta una señal, como, por ejemplo, encender una luz. La «presencia confirmada» aplica los umbrales y las condiciones obligatorias configuradas; es adecuada para acciones que requieren mayor certeza.

# Versiones compatibles

| Componente | Versión                     |
|-----------|-----------------------------|
| Debian    | Bookworm (12) y Trixie (13)   |
| Jeedom    | >= 4.6                      |

# Instalación

Descarga e instala el complemento desde el Market de Jeedom y, a continuación, actívalo.

# Uso

## Crear un dispositivo

Desde la página del complemento, haz clic en **Añadir**, asigna un nombre al dispositivo y actívalo. También puedes asociarle un objeto principal, una categoría y una descripción, igual que con el resto de dispositivos de Jeedom.

Un dispositivo debe estar activado para que sus comandos se recalculen cuando se produzcan cambios en los comandos utilizados en sus condiciones.

## Definir las condiciones

En la sección **Gestión de condiciones de presencia**, añade una línea por cada condición. Introduce una expresión de Jeedom en el campo **Presente si**; el botón de selección permite insertar un comando de información.

Cada línea tiene dos opciones:

- **Activo**: incluye la condición en el cálculo. Una condición inactiva se ignora.
- **Requisito**: si esta condición es falsa, la presencia confirmada se considera ausente, independientemente del número de condiciones verdaderas que haya.

Una condición activa verdadera suma 1 al número de condiciones verdaderas. Basta con ella para activar el comando **Presencia**, aunque no se cumpla otra condición marcada como obligatoria. Por lo tanto, una condición obligatoria no tiene ningún efecto sobre la presencia inmediata.

Los dispositivos se recalculan cuando cambian los comandos a los que hacen referencia en sus expresiones. También puedes configurar la actualización automática de los dispositivos si deseas que se actualicen periódicamente.

## Ajustar los umbrales

- **Umbral de presencia confirmada**: número mínimo de condiciones que deben cumplirse para confirmar la presencia. El valor por defecto es `2`.
- **Umbral de ausencia**: si el número de condiciones que se cumplen es menor o igual que este umbral, la presencia confirmada pasa a ausente. El valor por defecto es `0`.

El umbral de presencia confirmada debe ser superior a cero. El umbral de ausencia debe ser positivo o nulo y estrictamente inferior al umbral de presencia confirmada.

Cuando el número de condiciones verdaderas se sitúa entre los dos umbrales, el comando **Presencia confirmada** mantiene su estado anterior. Si alguna de las condiciones requeridas es falsa, el número utilizado para el cálculo de la confirmación se pone a cero; el número que muestra **Condiciones verdaderas**, por su parte, sigue siendo el recuento real de las condiciones activas verdaderas.

## Comandos creados

| Nombre | Tipo | Función |
| --- | --- | --- |
| Condiciones verdaderas | Digital | Número de condiciones activas evaluadas como verdaderas, sin aplicar el veto de las condiciones requeridas. |
| Presencia | Binario | Se considera verdadero siempre que al menos una de las condiciones activas sea verdadera. |
| Presencia confirmada | Binario | Estado determinado por los umbrales y las condiciones requeridas. |

Estos comandos se pueden utilizar en escenarios de Jeedom. Por ejemplo, **Presencia** puede activar una iluminación reactiva, mientras que **Presencia confirmada** puede servir como condición para una acción más compleja.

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
