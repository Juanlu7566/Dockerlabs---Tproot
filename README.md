# DockerLabs · Tproot

En este laboratorio encontré una puerta trasera en el servicio FTP. El acceso obtenido tenía privilegios de root desde el inicio y permitió leer la flag del laboratorio.

## 1. Despliegue y conectividad

Desplegué Tproot desde Kali. El contenedor recibió la IP privada `172.17.0.2` en mi entorno. Envié cuatro solicitudes ICMP y recibí cuatro respuestas, con un 0 % de pérdida.

Desde la carpeta con el paquete de Tproot y el script de DockerLabs, inicié el contenedor.

```bash
sudo bash auto_deploy.sh tproot.tar
```

En otra terminal, comprobé la conectividad. Si el despliegue asigna otra IP, sustituye la del ejemplo.

```bash
ping -c 4 172.17.0.2
```

![Despliegue del contenedor y dirección IP asignada](capturas/01-despliegue.png)

![Comprobación de conectividad mediante ICMP](capturas/02-conectividad.png)

## 2. Reconocimiento de servicios

Para guardar el inventario inicial de servicios, ejecuté el siguiente escaneo.

```bash
nmap -sVC -p- 172.17.0.2 -oN escaneo
```

Las opciones `-sV` y `-sC` activan la detección de versiones y los scripts predeterminados de Nmap. Con `-p-` revisé todos los puertos TCP y con `-oN escaneo` guardé el resultado. En mi instancia aparecieron dos puertos abiertos.

| Puerto | Servicio | Versión detectada |
| --- | --- | --- |
| 21/tcp | FTP | vsftpd 2.3.4 |
| 80/tcp | HTTP | Apache httpd 2.4.58 (Ubuntu) |

![Detección de vsftpd 2.3.4 en el puerto FTP](capturas/03-version-ftp.png)

Al visitar el servicio HTTP encontré la página predeterminada de Apache en Ubuntu. La revisión inicial de esa página no mostró una vía de entrada evidente, así que centré la investigación en FTP.

![Página predeterminada de Apache en Ubuntu](capturas/04-apache.png)

## 3. Puerta trasera de vsftpd

Al investigar la versión detectada encontré [CVE-2011-2523](https://www.cve.org/CVERecord?id=CVE-2011-2523). El registro describe una copia manipulada de vsftpd 2.3.4 distribuida durante un periodo concreto de 2011. La versión que anuncia el servidor es una pista. En este laboratorio, la aparición de un puerto adicional y la respuesta de la shell aportaron la evidencia del comportamiento.

El primer escaneo solo mostraba los puertos 21 y 80. En el segundo apareció también `6200/tcp`. Nmap recibió una respuesta en ese puerto y dejó el servicio sin identificar.

![Segundo escaneo con el puerto 6200/tcp abierto](capturas/05-segundo-escaneo.png)

Para comparar con el inventario inicial, repetí la detección de versiones. En la tabla del segundo escaneo aparecieron estas filas.

```text
21/tcp   open  ftp    vsftpd 2.3.4
80/tcp   open  http   Apache httpd 2.4.58 ((Ubuntu))
6200/tcp open  lm-x?
```

El signo de interrogación indica que la etiqueta de Nmap para el tercer puerto era provisional. La comprobación de la identidad en la sesión fue la que confirmó su impacto.

## 4. Confirmación del acceso y flag

La puerta trasera abrió una **shell remota**, es decir, una sesión que permitía ejecutar comandos en el contenedor. La salida de `id` confirmó `uid=0(root)` y `gid=0(root)`. Encontré la flag en `/root/root.txt`.

Dentro de la sesión, comprobé la identidad y leí el archivo del reto.

```bash
whoami
id
cat /root/root.txt
```

`whoami` devolvió `root` y la última línea de la captura muestra la flag.

![Identidad de root y contenido de root.txt](capturas/06-root-y-flag.png)

La última línea de `cat /root/root.txt` fue `261fd3f32200f950f231816b4e9a0594`.

## Mitigaciones

- Sustituir cualquier instalación afectada por un paquete verificado de un repositorio de confianza y revisar cómo se distribuyó el binario.
- Limitar la exposición de FTP a los equipos que lo necesiten e investigar puertos en escucha inesperados.
- Ante un acceso confirmado como root, aislar el sistema, preservar evidencias y reconstruirlo desde una imagen de confianza.
