# Integración de Fail2Ban 
Fail2ban es una herramienta IPS (Intrusion Prevention System) open source diseñada para proteger sistemas Linux/Unix expuestos a ataques de fuerza bruta, consultando fuentes de registros de eventos y tomando medidas como bloquear direcciones IP temporalmente. 
Es ideal para proteger servicios que usan SSH, HTTP, FTP etc.

## Objetivos y metas de la práctica

En esta práctica se ha trabajado:

- Configuración de Fail2ban en un sistema GNU/Linux.
- Entender el funcionamiento de los filtros y acciones de fail2ban.
- Analizar la integración fail2ban con nftables, identificando sus tablas, cadenas, reglas y conjuntos.
- Comprender la mecánica de detección de fail2ban y su relación con los sistemas de logging tanto con journald como con rsyslog.
- Manejo de las herramientas de línea de comandos de fail2ban como fail2ban-client y fail2ban-regex
- Verificación práctica del funcionamiento de Fail2ban mediante pruebas de autenticación SSH, detección de intentos fallidos y bloqueo y desbloqueo de direcciones IP.

## Entorno de laboratorio

| Componente | Configuración |
|---|---|
| Sistema operativo | Debian GNU/Linux 13 |
| Servicio protegido | OpenSSH |
| Puerto SSH | TCP 2244 |
| Firewall | nftables |
| Sistema de detección | Fail2ban 1.1.1 |
| Backend | systemd-journald |
| Acción de bloqueo | nftables |
| Tiempo de bloqueo | 1 hora |
| Ventana de detección | 10 minutos |
| Máximo de intentos | 5 |


### Los archivos de configuración

Fail2ban organiza su configuración en cuatro tipos principales:

| Archivo o directorio | Función |
|---|---|
| `fail2ban.conf` | Configuración global del demonio, como los parámetros de logging, socket y base de datos. |
| `filter.d/*.conf` | Filtros que especifican cómo detectar fallos de autenticación en los registros de los servicios. |
| `action.d/*.conf` | Acciones que definen los comandos para bloquear y desbloquear direcciones IP. |
| `jail.conf` | Define las jaulas, combinando filtros y acciones para proteger determinados servicios. |


No es recomendable, como es habitual, modificar los archivos `*.conf` de origen para facilitar las actualizaciones del paquete de software. Por el contrario, deberemos crear nuestros propios archivos de configuración como archivos `*.local`. 

En los archivos `.local` solamente especificaremos los ajustes que queremos cambiar y el resto de la configuración la dejamos tal y como esta en sus correspondientes archivos `.conf`. Además, como veremos, los archivos `.conf` son procesados en primer lugar. 

Adicionalmente a los archivos `.local` para `jail.conf` o `fail2ban.conf`, puede haber archivos en el directorio `*.d/` que contienen archivos `.conf` adicionales como dropins.

El orden de procesamiento de los archivos es el siguiente:

- `jail.conf`
- `jail.d/*.conf`
- `jail.local`
- `jail.d/*.local`

Como hemos dicho, se procesan primero los archivos `.conf` y luego los archivos personalizados `.local`.

### Ejemplos de archivos personalizados

| Archivo | Finalidad |
|---|---|
| `fail2ban.d/01_custom_log.conf` | Para personalizar la configuración del demonio Fail2ban |
| `jail.d/01_enable.conf` | Para activar una jaula específica |
| `jail.d/02_custom_port.conf` | Para personalizar los puertos de una jaula |

Los archivos de configuración tienen secciones especificadas como `[nombre sección]` y parámetros del tipo `nombre = valor`. Los valores se pasan separados por espacios aunque también según el manual se pueden pasar con lineas indentadas.

Los archivos de configuración pueden incluir a otros archivos de configuración. Esto se suele usar en `filters` y `actions`. Estas inclusiones son definidas en una sección llamada `[INCLUDES]`.

**`before`**:   Indica que el archivo será procesado antes del archivo actual.

**`after`**:    Indica que el archivo será procesado después del archivo actual.

Existen sintaxis más complejas que están fuera del alcance de esta práctica.

## Comprobar ajustes y el servicio SSH
Antes de meternos con el propio Fail2Ban, vamos a hacer algunas comprobaciones del demonio SSH `sshd`.

```bash
sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication)'
```

![ssh -T](images/sshd-t.png)

La salida nos muestra el puerto y los métodos de autenticación activos.

Confirmamos el puerto a la escucha

```bash
sudo ss -ltnp | grep sshd
```

![Comprobando el puerto](images/ss-ltnp.png)

## Configuración inicial
Creamos el archivo de configuración en `/etc/fail2ban/jail.local`

```text
[DEFAULT]

# Direcciones IP excluidas de los bloqueos
ignoreip = 127.0.0.1/8 ::1

# Tiempo de bloqueo
bantime = 1h

# Ventana temporal para contabilizar los fallos
findtime = 10m

# Numero maximo de intentos fallidos
maxretry = 5

# Accion de bloqueo mediante nftables
banaction = nftables
banaction_allports = nftables[type=allports]


[sshd]

# Activar proteccion SSH
enabled = true

# Puerto SSH de nuestro VPS
port = 2244

# Nombre del filtro
filter = sshd

# Sistema de logging
backend = systemd
```

**`ignoreip`** Indicamos direcciones IP excluidas, en este caso localhost tanto en IPv4 o IPv6, también es posible incluir otras direcciones de confianza.
**`bantime`** Duración del baneo.
**`findtime`** Intervalo durante el que se contabilizan los fallos.
**`maxretry`** Intentos máximos fallidos para provocar un bloqueo.
**`banaction`** Utiliza `nftables` para aplicar los bloqueos.
**`port`** El puerto de escucha, en este caso de la jaula `sshd`
**`backend`** Sistema sobre el que se apoya fail2ban para comprobar los registros de autenticación, lo dejamos en systemd para que use journald.

Una vez creado el archivo `jail.local` comprobamos que es correcto con:

```bash
sudo fail2ban-client -t
```

![Fail2ban-client -t](images/fail2ban-client-t.png)

Reiniciamos el servicio y comprobamos el estado:

```bash 
sudo systemctl restart fail2ban
```
```bash
sudo fail2ban-client status sshd
```
![Fail2ban-client status](images/fail2ban-client-status.png)


## Funcionamiento interno de Fail2ban
### Los filtros
Lo más importante, fail2ban no analiza paquetes ni conexiones, trabaja sobre los eventos que generan los servicios.

Fail2ban lee los logs y los enfrenta contra los filtros que fail2ban tiene para ese servicio en concreto, llevando la cuenta de intentos fallidos, cuando el numero de intentos alcanza el umbral configurado, ejecuta la acción de bloqueo.

Los filtros contienen expresiones regulares que permiten identificar los eventos de autenticación sospechosos. Fail2ban en su versión 1.1.1 incluye 96 filtros distintos para servicios como `sshd` `nginx` `apache` `dovecot` y muchos más en el directorio `/etc/fail2ban/filter.d/`

Por ejemplo, `sshd` puede generar un log de error tipo `sshd-session[15520]: banner exchange: Connection from ... port 4182: invalid format` Fail2ban analiza el mensaje, identifica mediante el filtro que se trata de un fallo de autenticación y extrae la dirección IP. El filtro utiliza diferentes patrones de expresiones regulares porque OpenSSH genera mensajes distintos según el tipo de autenticación y motivo de rechazo. 

Los filtros, como el de `sshd` disponen de diferentes niveles de detección:
`normal`: detección convencional
`ddos`: detecciones relacionadas con comportamientos anómalos de conexión compatibles con ataques de denegación de servicio.
`extra`: incorpora patrones adicionales
`aggressive`: combina los modos `extra` y `ddos`. 

![Extracto de sshd.conf](images/sshd.conf.png)

Otra nota interesante sobre el filtro `sshd` es el campo `publickey=nofail` que viene configurado por defecto y evita contabilizar los fallos de autenticación mediante clave pública como fallos de autenticación. Sin embargo, cuando se intenta acceder con un usuario inexistente, OpenSSH genera un evento independiente Invalid user, que sí coincide con uno de los patrones del filtro y puede incrementar el contador de Fail2ban.

![Extracto de sshd.conf](images/fail2ban-client-status-sshd.png)

### El sistema de `backend`

El backend es el sistema desde el que fail2ban obtiene los registros, en nuestro caso `systemd-journald`. Podemos ver los logs de `sshd` con `journalctl`

```bash
sudo journalctl -u ssh.service -n 15
```

**-n N** Lista los N últimos mensajes.

Podemos comprobar que filtro esta usando nuestra jail con:

```bash
sudo fail2ban-client status sshd
```

El apartado `Journal matches` muestra los criterios que utiliza el backend systemd para seleccionar los eventos del journal que serán procesados por la jaula. Estos criterios se definen mediante el parámetro `journalmatch` del filtro correspondiente. En nuestro caso, permiten seleccionar los eventos relacionados con el servicio SSH y los procesos asociados a OpenSSH.

`Journal matches` emplea la sintaxis de `journalctl` por tanto sabemos que selecciona los eventos que pertenecen a la unidad `ssh.service` o que tienen como procesos emisor `sshd`.

También podemos probar una herramienta muy útil para probar el filtro contra nuestro journal:

```bash
sudo fail2ban-regex systemd-journal sshd
```

Este comando enfrenta el filtro `sshd` contra los registros de `systemd-journald` y nos mostrará estadísticas como el número de líneas, 
número de coincidencias, mensajes no reconocidos.

### Las `actions`
Las acciones son archivos en el directorio `/etc/fail2ban/action.d/` que definen los comandos a ejecutar cuando una `jail` bloquea o desbloquea una dirección IP. Las `actions` de tipo firewall como `nftables` `iptables-multiport` `ufw` `firewallcmd-rich-rules` bloquean las direcciones, otras acciones
envían emails `sendmail-whois`, notificaciones `apprise` o informes de abuso `abuseipdb`. Fail2ban 1.1.1 viene con 66 acciones, cada `jail`puede contener varias acciones.

Existen varias categorias de `actions`:

**Firewall (ban)**: Bloquean el tráfico desde una IP, tenemos que usar la coincidente con el sistema de firewall que usemos. En nuestro caso utilizamos la acción `nftables`, que permite aplicar los bloqueos mediante conjuntos dinámicos del firewall. La variante `nftables[type=allports]` permite bloquear todos los puertos de la dirección IP afectada.

**Notificaciones**: Envía alertas por mail.

**Informes/Reporting**: Comparten la dirección IP atacante con servicios de blocklist como abuseipdb.

**Testeo y pruebas**: Escriben los baneos a un fichero en vez de tocar la configuración de firewall, ideal para probar.

Para comprobar que `action` están cargadas podemos usar:

```bash
sudo fail2ban-client get sshd actions
```

![fail2ban actions](images/fail2ban-actions.png)

Para testear la acción de nuestra `jail` sshd vamos a ejecutar el siguiente comando.

```bash
sudo fail2ban-client set sshd banip 192.0.2.15
```
Ahora, si comprobamos el ruleset de nftables, vamos a ver que fail2ban ha creado su propia tabla, cadenas y reglas:

```bash 
sudo nft list table inet f2b-table
```

Observamos como se ha añadido la dirección IP que hemos usado de prueba a la tabla, la acción esta en funcionamiento.

![fail2ban test action](images/fail2ban-test-action.png)

Para eliminar el bloqueo ejecutamos:

```bash
sudo fail2ban-client set sshd unbanip 192.0.2.15
```

![fail2ban unban](images/fail2ban-unban.png)

En la captura podemos ver como la dirección IP ya no esta en la regla de la tabla.

Fail2ban administra sus propios elementos dinámicos sin tener que modificar las reglas permanentes de nuestro firewall 
con una `base chain` nftables asociada al hook `input` y prioridad -1 en la configuración habitual. Esto significa que procesa el tráfico dirigido al propio servidor antes de nuestra cadena de filtrado habitual, que normalmente utiliza prioridad 0 o tambien llamada `filter`.

Para la `jail` utiliza conjuntos `sets` nftables como 
```text
addr-set-sshd
addr6-set-sshd
```
El primero almacena direcciones IPv4 y el segundo direcciones IPv6.

Esta es otra de las ventajas de `nftables`: podemos almacenar múltiples direcciones en un conjunto y comprobar su pertenencia sin tener que crear una regla independiente por cada dirección IP.

Cuando una dirección IP alcanza el umbral de fallos, Fail2ban ejecuta una acción equivalente a:

```bash
nft add element inet f2b-table addr-set-sshd { 203.0.113.45 }
```

La tabla de fail2ban contiene estos elementos que merece la pena repasar sobre `nftables`:
| Elemento | Función |
|---|---|
|`inet f2b-table` | Tabla independiente de Fail2ban |
|`addr-set-sshd` | Conjunto de direcciones IPv4 bloqueadas por SSH |
|`f2b-chain` | Cadena base que inspecciona el tráfico entrante |
|`hook input` | Procesa paquetes dirigidos al propio servidor |
|`priority -1` | Prioridad de ejecución de la cadena |
|`@addr-set-sshd` | Consulta de pertenencia al conjunto |
|`reject` | Rechazo de los paquetes que coinciden |

La tabla `f2b-table` se crea bajo demanda, normalmente cuando se produce el primer bloqueo. Por eso, es normal que todavía no aparezca en `nft list ruleset` y no significa que Fail2ban esté fallando.

Es recomendable utilizar siempre Fail2ban para retirar los bloqueos, en lugar de eliminar directamente los elementos con nft.

### Auditoría con autenticación válida y erronea
Vamos a comprobar in situ el funcionamiento de fail2ban.
Primero, nos conectaremos a la máquina de manera válida y legítima con el usuario y clave privada correctos, veremos como tanto journald como rsyslog detectan los eventos. En este caso fail2ban no ejecutara ninguna acción puesto que los eventos son autenticaciones correctas.

Para verificar en tiempo real el registro de eventos de systemd-journald usamos `journalctl`:

```bash
sudo journalctl -f -u ssh
```
![Ejemplo journalctl](images/ssh-login-success-journalctl.png)

Como podemos ver en la captura, `systemd-journald` registra correctamente el evento de autenticación.

En el caso de rsyslog, podemos comprobar el archivo `/var/log/auth.log` en tiempo real con la herramienta `tail`:

```bash
sudo tail -f /var/log/auth.log
```

![Ejemplo rsyslog](images/ssh-login-success-rsyslog.png)

Al igual que en el ejemplo, rsyslog registra el evento correctamente de las `facility` auth y authpriv. `rsyslog` recibe los eventos reenviados por `systemd-journald` mediante el socket Unix `/run/systemd/journal/syslog`, proporcionado por `syslog.socket`. Esta comunicación está habilitada mediante la directiva `ForwardToSyslog=yes` en la configuración de journald. `rsyslog` recibe los mensajes a través del módulo `imuxsock` y los distribuye conforme a sus reglas de configuración, almacenándolos en `/var/log/auth.log`.

Es importante destacar que Fail2ban utiliza directamente `systemd-journald` mediante su backend systemd, por lo que no depende de `rsyslog` ni de los ficheros tradicionales de registro.

Ahora viene lo interesante, vamos a comprobar cómo reacciona fail2ban a intentos de autenticación usando un usuario de nombre "admin", que no existe en nuestro sistema pero que es habitual ver su uso por parte bots.

![Ejemplo login fallido y baneo](images/ssh-login-failed.png)

En la captura podemos ver la detección de cinco intentos de autenticación con un usuario inexistente "admin" y el bloqueo automático de la dirección IP de origen mediante Fail2ban y nftables.

### Conclusiones

La práctica ha permitido implementar y verificar la integración de Fail2ban con `nftables` en Debian 13, utilizando `systemd-journald` como fuente de eventos para la detección de intentos de autenticación SSH fallidos. Se ha comprobado el funcionamiento conjunto de `journald` y `rsyslog`, observando cómo ambos registran los eventos generados por OpenSSH, así como la independencia de Fail2ban respecto a los ficheros tradicionales de registro. Mediante una prueba controlada con un usuario inexistente "admin", se ha verificado que Fail2ban identifica los intentos fallidos mediante el filtro `sshd`, contabiliza las incidencias conforme a los umbrales configurados y ejecuta automáticamente la acción de bloqueo sobre nftables. Finalmente, se ha comprobado la incorporación de la dirección IP de origen al conjunto dinámico de bloqueo, demostrando la interacción entre el sistema de registro, el motor de detección de Fail2ban y el subsistema Netfilter del kernel Linux.

Esta implementación proporciona una capa adicional de protección frente a intentos reiterados de autenticación no autorizada, manteniendo separadas las responsabilidades del firewall y del sistema de detección y respuesta.










