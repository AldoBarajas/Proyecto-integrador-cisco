# README — Infraestructura de Red Cisco
## Proyecto: Ferretería

### 1. Descripción del proyecto

Este documento describe la infraestructura de red implementada para el proyecto Ferretería, una tienda digital de productos de ferretería.

El objetivo es establecer una red LAN que permita conectar cuatro computadoras cliente con una laptop que funciona como servidor, donde se aloja el sitio web y su base de datos SQL Server.

La infraestructura utiliza dispositivos de red Cisco para permitir la comunicación entre los equipos y facilitar la administración de la red.

### 2. Topología de red

La infraestructura está compuesta por:

- 1 router Cisco.
- 1 switch Cisco administrable.
- 1 laptop que funciona como servidor web y de base de datos.
- 4 computadoras cliente.
- Cables Ethernet para las conexiones de red.
- Cable de consola para configurar el switch mediante PuTTY.

**Distribución física:**

- El router se conecta al switch.
- La laptop servidor se conecta directamente al switch.
- Las cuatro computadoras cliente se conectan directamente al mismo switch.
- Una computadora administrativa puede utilizarse para configurar el switch mediante PuTTY y el cable de consola.

### 3. Objetivo de la red

Permitir que las cuatro computadoras cliente accedan al sitio web de Ferretería alojado en la laptop servidor, utilizando la dirección IP local del servidor.

La comunicación se realiza dentro de una red de área local (LAN), sin depender de una conexión a Internet.

### 4. Funciones de los dispositivos

| Dispositivo | Función |
|---|---|
| Router Cisco | Comunicación y administración del tráfico de red. |
| Switch Cisco | Interconectar todos los equipos de la red LAN. |
| Laptop servidor | Alojar el sitio web y la base de datos SQL Server. |
| PC cliente 1 | Acceder al sitio web. |
| PC cliente 2 | Acceder al sitio web. |
| PC cliente 3 | Acceder al sitio web. |
| PC cliente 4 | Acceder al sitio web. |

### 5. Configuración y administración

La configuración del switch se realiza mediante una conexión de consola utilizando el programa PuTTY.

Entre las actividades de configuración y administración se contemplan:

- Acceso al modo privilegiado.
- Configuración del nombre del dispositivo.
- Configuración de contraseñas de acceso.
- Configuración de interfaces.
- Configuración de seguridad de puertos, cuando el equipo lo permita.
- Verificación del estado de las interfaces.
- Pruebas de conectividad entre los dispositivos.

### 6. Direccionamiento IP

Se propone utilizar la siguiente red como ejemplo de direccionamiento:

**Red LAN:** `192.168.10.0/24`

| Dispositivo | Dirección IP |
|---|---|
| Router | 192.168.10.1 |
| Laptop servidor | 192.168.10.10 |
| PC cliente 1 | 192.168.10.20 |
| PC cliente 2 | 192.168.10.21 |
| PC cliente 3 | 192.168.10.22 |
| PC cliente 4 | 192.168.10.23 |

**Máscara de subred:** `255.255.255.0`

**Puerta de enlace:** `192.168.10.1`

> Nota: Estas direcciones son una propuesta de ejemplo. Deben coincidir con la configuración real de los equipos para que exista comunicación.

### 7. Servidor web

La laptop servidor ejecuta la aplicación web Ferretería mediante Node.js.

El servidor utiliza el puerto `3000` para atender las solicitudes de los usuarios.

Dirección de acceso local de ejemplo:

`http://192.168.10.10:3000`

Para que las computadoras cliente puedan acceder:

1. La laptop servidor debe estar encendida.
2. El servidor Node.js debe estar ejecutándose.
3. La laptop y las computadoras cliente deben estar conectadas a la misma red.
4. El firewall debe permitir las conexiones entrantes al puerto 3000.
5. SQL Server debe estar funcionando para las operaciones que requieren acceso a la base de datos.

### 8. Pruebas de conectividad

Para comprobar el funcionamiento de la red se pueden realizar las siguientes pruebas:

**Prueba 1. Verificar la configuración IP**

En cada computadora ejecutar:

`ipconfig`

Esto permite revisar la dirección IP, máscara de subred y puerta de enlace.

**Prueba 2. Comprobar comunicación con el servidor**

Desde una computadora cliente ejecutar:

`ping 192.168.10.10`

Una respuesta satisfactoria indica que existe comunicación IP con el servidor.

**Prueba 3. Comprobar acceso al sitio web**

Abrir un navegador en una computadora cliente e ingresar:

`http://192.168.10.10:3000`

Si la página carga correctamente, se confirma que el servidor web es accesible desde la red LAN.

### 9. Seguridad de la red

Se consideran las siguientes medidas de seguridad:

- Utilizar contraseñas para administrar los dispositivos.
- Restringir el acceso a la configuración del switch.
- Proteger los puertos físicos cuando sea compatible con el equipo.
- Mantener actualizado el software de los dispositivos.
- Permitir únicamente los servicios necesarios.
- Configurar el firewall del servidor para limitar conexiones no autorizadas.

### 10. Resultados esperados

Al finalizar la implementación, se espera que:

- Los cinco equipos estén conectados al switch.
- El router se encuentre conectado a la red.
- Las computadoras cliente puedan comunicarse con la laptop servidor.
- El sitio web Ferretería pueda abrirse desde las cuatro computadoras.
- La administración del switch pueda realizarse mediante PuTTY.
- La infraestructura permita demostrar el funcionamiento de una red LAN aplicada a un sistema comercial.

### 11. Conclusión

La infraestructura de red propuesta permite integrar los conocimientos de redes y telecomunicaciones con el desarrollo del proyecto Ferretería.

Mediante el uso de un router, un switch administrable y una laptop como servidor, se establece una red LAN que permite compartir el acceso a una aplicación web entre diferentes equipos.

Esta implementación demuestra cómo una infraestructura de red puede utilizarse para ofrecer servicios digitales dentro de un entorno de trabajo local.
