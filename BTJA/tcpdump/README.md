# tcpdump

## Prácticas de nivel fundamental con tcpdump

Ejercicios con tcpdump del curso BTJA de Blue Security Team-Centri. 

## PCAP 4

### 1. How many UDP packets have been captured?

```bash
tcpdump -r SBT-PCAP4.pcap udp | wc -l
```

![Ejercicio 1](images/PCAP1-1.png)

Respuesta: 3290

### 2. How many TCP packets have both the SYN and ACK flags set?

Consulto en las paginas man de tcpdump y en pcap-filter y construimos el siguiente comando usando 
la expresión de pcap-filter.

```bash
tcpdump -r SBT-PCAP4.pcap 'tcp[tcpflags] == (tcp-syn|tcp-ack)' | wc -l
```

Respuesta: 20

![Ejercicio 2](images/PCAP1-2.png)



### 3. Which version of Chrome was used to connect to securityblue.team?

```bash
tcpdump -A -r SBT-PCAP4.pcap port 80 | grep 'Chrome'
```
- **-A** Extrae el contenido en ASCII
- **-r** Lee paquetes desde un fichero
- **port 80** Sintaxis de pcap-filter que filtra el puerto 80

Se pasa por una pipe a `grep` para filtrar coincidencias con `security`.

Respuesta: 80.0.3987.87

![Ejercicio 3](images/PCAP1-3.png)

### 4. How many packets have a TTL value of 38?

De nuevo, consultamos las paginas man de tcpdump, vemos la opción -v y construimos el comando.

```bash
tcpdump -v -r SBT-PCAP4.pcap | grep -c 'ttl 38' 
```

**-v**: Primer modo verbose. 

Respuesta: 710 

![Ejercicio 4](images/PCAP1-4.png)


## PCAP 5

### 1. What is the name of the PNG file on the webserver at 192.168.56.111?

```bash
tcpdump -A -r SBT-PCAP5.pcap ip src 192.168.56.111 | grep -i 'PNG'
```

- **ip src**: Expresión pcap filter que muestras los paquetes cuyo origen es la IP indicada.
- **-A**: Muestra el paquete en ASCII.

ojo es propRietary, no propietary!!

Respuesta: proprietary.png

![Ejercicio 1](images/PCAP2-1.png)

### 2. Which version of OpenSSH is running on the server?

Vemos que el servidor esta en 192.168.56.111 y su version es OpenSSH_7.9p1

```bash
tcpdump -A -r SBT-PCAP5.pcap port 22 | grep -i -m 1 'OpenSSH'
```

**-m 1**: Imprime la primera coinicidencia del patrón.


Respuesta: 7.9p1

![Ejercicio 2](images/PCAP2-2.png)

### 3. On which port is the .zip file being served?

Este me ha costado un poco más. Primero he buscado algo relacionado con `zip`.

Los resultados mostraban un archivo ziptest.txt, usando grep con la opción -B 3 he visto las líneas anteriores
a la coincidencia mostrandose la IP origen y destino de la transacción pero el puerto del protocolo estaba nominal como
notify-srvr. Buscamos en el manual de tcpdump y usamos la opción -n que no traduce el protocolo.

```bash
tcpdump -A -n -r SBT-PCAP5.pcap | grep -B 3 'zip'
```

Respuesta: 3016

![Ejercicio 3](images/PCAP2-3.png)

### 4. When was a packet with a TCP checksum value of 53203 captured? (Format: xx:xx:xx.xxxxxx)

Y este si que me ha costado, más que nada por convertir 53203 de Hex a Dec usando exclusivamente Bash.
Despues de bastante rato probando e investigando, con el mismo builtin `printf` es muy sencillo y lo 
he integrado usando una sustitución de comando de Bash en el `grep`.

```bash
tcpdump -v -r SBT-PCAP5.pcap tcp | grep -B 1 "0x$(printf "%x" 53203)"
```

**%x** Es una función de conversión de entero a hexadecimal que ofrece la versión builtin de `printf` en Bash.


Respuesta: 12:04:46.207925

![PCAP2 Ejercicio 4](images/PCAP2-4.png)



