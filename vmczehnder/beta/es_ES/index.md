---
layout: default
title: Documentación sobre sistemas de ventilación mecánica controlada (VMC) (Zehnder/Storkair)
lang: es_ES
pluginId: vmczehnder
---

# Descripción

Complemento que permite conectar un sistema de ventilación mecánica controlada (VMC) de la marca Zehnder —también conocida como Storkair, ComfoAir o Wernig— a través del puerto serie (RS232) que utiliza el CCEase/ComfoSense.
Los siguientes modelos deberían ser compatibles, aunque no todos se han probado:

- ComfoAir 180, 200, SL 330, 350
- ComfoD 250/350/450/550
- WHR 920/930/950/960

# Versiones compatibles

| Componente | Versión                     |
|-----------|-----------------------------|
| Debian    | Bookworm (12) y Trixie (13)   |
| Jeedom    | >= 4.5                      |

# Instalación de equipos

## Requisitos previos

Necesitarás una Raspberry Pi o cualquier otro sistema que funcione con Debian ([ver las versiones compatibles](#versiones-compatibles)).
Si tu Jeedom está cerca del sistema de ventilación mecánica controlada (VMC), puedes utilizarlo, pero te recomiendo separar ambas funciones.
El resto de la documentación da por hecho que dispones de una Raspberry Pi, distinta de Jeedom.

Debes instalar tu Raspberry Pi, conectarla a la red con una dirección IP fija y activar SSH.
Esta Raspberry alojará un demonio que se encargará de la conexión entre el sistema de ventilación mecánica controlada (a través de su interfaz serie, véase más abajo) y el complemento (a través de MQTT). La conexión SSH sirve para instalar y configurar el demonio remoto.

El complemento requiere una instalación operativa del complemento «MQTT Manager (MQTT2)»; si aún no lo tienes instalado en tu sistema, se instalará automáticamente, pero tendrás que completar su configuración (consulta la documentación de *MQTT Manager*).

En este punto, se recomienda actualizar ya tu Raspberry Pi (apt-get update, apt-get upgrade) para agilizar la instalación del demonio más adelante (véase más abajo).

> **Importante**
>
> Se debe instalar sudo en el equipo conectado al sistema de ventilación mecánica controlada (VMC); el usuario que utilice el complemento debe pertenecer al grupo sudoers y tener permiso para ejecutar un comando sudo sin necesidad de confirmar su contraseña.

## Conexión del sistema de ventilación mecánica controlada (VMC)

El complemento se comunicará con el sistema de ventilación mecánica controlada (VMC) a través de la interfaz RS232. En el VMC, esta interfaz está disponible:

- ya sea a través de un bloque de terminales (4 hilos) al que quizá esté conectado el CCEase, si es que tienes uno,
- ya sea un puerto DB9,
- o, en ocasiones, un puerto RJ45.

![Imagen de la interfaz serie](../images/connectorBoard_picture.jpg "Interface série")

![Esquema de la interfaz serie](../images/connectorBoard_schema.png "Schéma interface série")

Tendrás que conectar esta interfaz a la Raspberry Pi.
Existen adaptadores DB9-USB; es la opción más sencilla si tu sistema de ventilación mecánica controlada (VMC) dispone de un puerto DB9.

![Adaptador DB9-USB](../images/db9_usb_adaptor.jpg "Adaptateur db9-usb")

Si no dispone de un puerto DB9, también existen adaptadores de bornero a DB9 para conectar posteriormente un adaptador DB9-USB; a continuación, deberá conectar los cables al bornero del sistema de ventilación mecánica controlada (VMC) o al puerto RJ45.

![Adaptador de regleta de bornes_db9](../images/bornier_db9_adaptor.jpg "Adaptateur bornier_db9")

## Conexión de una unidad CCEase o ComfoSense (opcional)

La VMC suele tener un único puerto RS232: si la Pi lo utiliza, la caja de pared ya no se puede conectar a él. En ese caso, puedes conectar la caja a la Pi mediante un segundo adaptador USB-RS232: el demonio se encarga entonces de gestionar la comunicación entre la caja y la VMC, y ambos pueden utilizarse al mismo tiempo con Jeedom.

- Solo los cables de comunicación y la toma de tierra de la caja se conectan al adaptador. La alimentación de 12 V de la caja permanece conectada al sistema de ventilación mecánica controlada (VMC), **nunca al adaptador USB**.
- El dispositivo solo funciona si el demonio está en ejecución: muestra un error de conexión si el servicio o el Pi están detenidos. Tras reiniciar el servicio, puede tardar unos veinte segundos en volver a conectarse.
- El demonio ajusta automáticamente la hora del reloj de un CCEase, incluso cuando se cambia al horario de verano o de invierno.

# Instalación del complemento

> **Consejo**
>
> Para utilizar el plugin, debes descargarlo, instalarlo y activarlo como cualquier otro plugin de Jeedom.

No es necesario realizar ninguna configuración adicional aquí.

# Configuración de los dispositivos

## Creación del dispositivo en tu Jeedom

- Accede a la página de configuración de los equipos a través del menú «Plugins», luego «Confort» y «VMC (Zehnder/Storkair)»;
- Haz clic en «Añadir» y ponle un nombre;
- Accederás a la página de configuración del dispositivo. Configura allí las opciones habituales de Jeedom y no olvides **activar** tu nuevo dispositivo.

La pestaña *Equipamiento* contiene a continuación tres bloques, que deben rellenarse en este orden:

1. *Conexión al pi*: datos de conexión SSH;
2. *Puertos serie del Pi*: los adaptadores a los que están conectados el sistema de ventilación mecánica controlada (VMC) y, en su caso, la caja;
3. *Servicio en el pi*: el estado y la versión del demonio, así como los botones para instalarlo y configurarlo.

## Conexión al Pi (configuración de SSH)

En el bloque *Conexión al Pi*, introduce:

- *Dirección IP*: la de la Raspberry que se ha instalado previamente y que está conectada al sistema de ventilación mecánica controlada;
- *Puerto SSH*: solo si es diferente del puerto predeterminado (22);
- *Usuario*: solo si es distinto de «pi»;
- *Contraseña*: la de este usuario.

> **Importante**
>
> El usuario configurado debe pertenecer al grupo «sudoers» y tener permiso para ejecutar «sudo» sin tener que volver a introducir la contraseña.

A continuación, **haz una copia de seguridad** de tu equipo antes de pasar al siguiente paso.

## Instalación y configuración del demonio

### Primera instalación

Tras guardar la configuración, los menús desplegables del bloque *Puertos serie del Pi* deberían mostrar los adaptadores USB detectados en el Pi, por ejemplo, *Puerto USB 1.3 - ttyUSB0 (FT232R USB UART)*. Si no es así:

- Comprueba los datos de inicio de sesión: dirección IP, nombre de usuario y contraseña;
- Comprueba que el adaptador USB esté bien conectado al Pi;
- Haz clic en el botón **Actualizar la lista de puertos**.

A continuación, selecciona los puertos:

- *Puerto serie del sistema de ventilación mecánica controlada (VMC)*: el puerto del adaptador conectado al sistema de ventilación mecánica controlada (VMC);
- *Puerto serie de la caja*: el puerto del adaptador conectado a la caja CCEase o ComfoSense. Deja *Ninguno* si no tienes ninguna caja conectada al pi.

> **Consejo**
>
> El puerto registrado corresponde al puerto USB del Raspberry Pi: mantén siempre cada adaptador conectado al mismo puerto. Si tienes dos adaptadores y no sabes cuál elegir, desconecta el que está en la caja y, a continuación, haz clic en **Actualizar la lista de puertos**: el que quede en la lista es el de la VMC.

**Guarda** el equipo y, a continuación, en el bloque *Servicio en el Pi*, haz clic en el botón **Instalar el servicio**. Esto puede tardar un rato: recibirás notificaciones periódicas sobre el progreso.

La instalación incluye:

- copiar los archivos necesarios en la Raspberry Pi (a través de SSH);
- instalar las dependencias;
- Iniciar el servicio.

Si todo va bien, el servicio empieza a enviar la información del sistema de ventilación mecánica controlada y su *Estado* pasa a *OK*.

### Actualización del servicio

Una actualización del complemento puede incluir una nueva versión del servicio instalado en la Raspberry Pi. En ese caso, el complemento te avisa en el centro de mensajes y en la página de estado, y la página del dispositivo muestra la versión disponible. A continuación, haz clic en **Actualizar el servicio**.

Si el servicio ya está actualizado, ese mismo botón pasa a ser **Reinstalar el servicio**.

Los puertos `/dev/ttyUSB...` configurados con una versión anterior del complemento se sustituyen automáticamente por el puerto USB correspondiente durante esta actualización.

### Cambio de configuración

Si cambia uno de los puertos serie que se van a utilizar, deberá, tras guardar la configuración del equipo, volver a aplicar la configuración. Para ello, puede hacer clic en el botón **Aplicar la configuración y reiniciar**. Este botón también sirve para reiniciar simplemente el servicio.

## Eliminación del equipo

Al eliminar el equipo o desinstalar el complemento, el servicio se detiene y se desinstala del Raspberry Pi, junto con su entorno Python. Solo se conservan los paquetes del sistema instalados a través de apt (python3, pip...), ya que otras aplicaciones pueden utilizarlos.

Si no se puede acceder a la Pi en ese momento, el equipo se eliminará de todos modos. A continuación, puedes desinstalar el servicio con estos comandos, que debes ejecutar en la Pi:

```bash
sudo systemctl disable --now zehnder2mqtt.service
sudo rm -f /etc/systemd/system/zehnder2mqtt.service
sudo systemctl daemon-reload
sudo rm -rf /opt/zehnder2mqtt
```

# Configuración del sistema de ventilación mecánica controlada

La pestaña *Configuración* muestra la información leída desde el sistema de ventilación mecánica controlada (VMC):

- los contadores de consumo, con un botón para poner a cero el contador de los filtros;
- el caudal de insuflación y extracción de cada velocidad de ventilación;
- los distintos temporizadores (interruptor del baño, campana extractora, refuerzo, aviso de los filtros).

El modelo y las versiones del sistema de ventilación mecánica controlada (VMC) se muestran en la sección *Información* de la pestaña *Equipamiento*.

Esta información se actualiza automáticamente cada vez que se inicia el servicio. Por lo tanto, normalmente no es necesario utilizar el botón **Recargar la configuración** de la pestaña *Equipos*. Si lo utilizas, los nuevos valores aparecerán al cabo de unos segundos.

# Controles

Todos los pedidos creados se encuentran, como es lógico, en la pestaña *Pedidos*.
Encontrarás un botón para volver a crear los comandos que faltan en tu equipo. Realizar esta acción no conlleva ningún riesgo, ya que nunca se sustituirá ni se sobrescribirá ningún comando existente.

Además de los datos informativos (velocidad actual de ventilación, temperaturas registradas...), que se actualizan automáticamente, existen:

- un comando para cada velocidad de ventilación (0-ausente, 1-lenta, 2-media, 3-rápida) para definir la velocidad de ventilación correspondiente.
Puedes utilizar estos comandos en tus escenarios para, por ejemplo, reducir la velocidad cuando no haya nadie en casa, durante las vacaciones o por la noche, o aumentarla en caso de que suba la humedad en el baño y/o la cocina (mediante sensores independientes).
- un comando para definir la temperatura de confort, que admite un valor comprendido entre 12 °C y 28 °C. La temperatura de confort determina si el sistema de ventilación mecánica controlada (VMC) utiliza o no el bypass (para enfriar la vivienda en caso de sobrecalentamiento; véase el manual del VMC). No se recomienda cambiar este valor con frecuencia, ya que el VMC se encargará de su gestión una vez definida la temperatura, y es probable que esta ya esté configurada correctamente en su instalación.

El comando *Conectado* indica si el demonio remoto está funcionando **y** si el sistema de ventilación mecánica controlada (VMC) le responde. Pasa a 0 si el servicio o el Raspberry Pi se detienen, o si el VMC lleva aproximadamente un minuto sin responder (cable desconectado, puerto serie incorrecto...).

Si hay un dispositivo CCEase o ComfoSense conectado al pi, el comando *Temperatura del dispositivo* muestra la temperatura ambiente transmitida por el dispositivo. Si es sistemáticamente demasiado alta o demasiado baja, puedes corregirla en la configuración avanzada del comando, utilizando la fórmula de cálculo (por ejemplo, `#value# - 4`).

## Modo automático, modo «boost» y ventiladores activos

Estos comandos solo se crean si hay un mando a distancia conectado al Pi. El VMC no dispone de comandos para estos ajustes: el servicio simula una pulsación de las teclas del mando y, a continuación, comprueba el resultado en la pantalla del VMC.

- *Modo automático* y *Modo manual*: en modo automático, el sistema de ventilación mecánica controlada (VMC) sigue el programa horario definido en la centralita CCEase. Con un ComfoSense, es la centralita la que gestiona este modo: estos dos mandos y su estado no funcionan.
- *Boost activado* y *Boost desactivado*: ventilación a la velocidad máxima durante un tiempo limitado. Este tiempo se ajusta en el sistema de ventilación mecánica controlada (parámetro P27 de la unidad) y se muestra en la pestaña *Configuración* del equipo.
- *Insuflación y extracción*, *Solo insuflación* y *Solo extracción*: selección de los ventiladores activos. Esta selección permanece activa hasta el próximo cambio. Con un solo ventilador, ya no hay recuperación de calor.

Un cambio puede tardar unos segundos. No se lleva a cabo si el dispositivo muestra algo distinto a su pantalla principal (menú, temperatura, error...): el registro del servicio lo indica.

> **Atención**
>
> El modo «*Solo extracción*» crea una presión negativa en la vivienda. Si hay una estufa o una chimenea que toma el aire de la estancia, los humos y el monóxido de carbono pueden ser aspirados hacia el interior de la vivienda. El sistema de ventilación mecánica controlada (VMC) también pasa brevemente por este modo para pasar al modo «*Solo insuflación*», y puede permanecer en él si el cambio no se produce.

# Rendimiento

El complemento calcula el rendimiento del sistema de ventilación mecánica controlada (VMC) mediante la fórmula del rendimiento del aire fresco: ηt = (T°C del aire insuflado – T°C del aire fresco) / (T°C del aire extraído – T°C del aire fresco)

El resultado obtenido te da una indicación del grado de suciedad de tus filtros: unos filtros sucios reducirán el rendimiento del sistema de ventilación mecánica controlada.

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

# ¿Te gusta el plugin?

Si te facilita el día a día, una pequeña aportación ayuda a mantener vivo el proyecto.

[![Patrocinador Mips2648](https://img.shields.io/badge/Sponsor-Mips2648-ea4aaa?logo=githubsponsors)](https://github.com/sponsors/Mips2648)
