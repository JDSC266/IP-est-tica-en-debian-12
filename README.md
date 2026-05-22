# Guia: IP estatica en Debian 12 sin DHCP

Esta guia deja configurada una IP estatica en Debian 12 usando la opcion clasica con `/etc/network/interfaces`, elimina DHCP para IPv4 y muestra como comprobar que los DNS realmente estan en uso.

## 1. Identificar la interfaz de red

Ejecuta:

```bash
ip -br addr
ip route
```

Busca el nombre de tu interfaz, por ejemplo:

- `ens18`
- `enp0s3`
- `eth0`

Tambien identifica estos datos:

- IP fija deseada: ejemplo `192.168.1.50`
- Mascara o prefijo: ejemplo `/24`
- Gateway: ejemplo `192.168.1.1`
- DNS primario: ejemplo `1.1.1.1`
- DNS secundario: ejemplo `1.0.0.1`

## 2. Editar la configuracion clasica de red

Abre el archivo:

```bash
sudo nano /etc/network/interfaces
```

Ejemplo de configuracion:

```ini
auto lo
iface lo inet loopback

auto ens18
iface ens18 inet static
    address 192.168.1.50/24
    gateway 192.168.1.1
    dns-nameservers 1.1.1.1 1.0.0.1
```

## 3. Eliminar DHCP

Si existe una linea o bloque como este, debes quitarlo o comentarlo:

```ini
iface ens18 inet dhcp
```

La interfaz no debe quedar con `dhcp` si quieres IP fija.

## 4. Reiniciar la red

Aplica los cambios con:

```bash
sudo systemctl restart networking
```

Si estas conectado por SSH, hazlo con cuidado. Una opcion prudente es programar un reinicio por si pierdes acceso:

```bash
sudo shutdown -r +5
```

Despues de probar que todo quedo bien, cancelas el reinicio:

```bash
sudo shutdown -c
```

## 5. Verificar que la IP estatica quedo aplicada

Ejecuta:

```bash
ip -br addr
ip route
```

Debes ver:

- Tu IP fija en la interfaz correcta
- La ruta por defecto apuntando al gateway configurado

## 6. Ver los DNS configurados

Sin editar archivos, puedes consultar:

```bash
cat /etc/resolv.conf
```

Deberias ver algo parecido a:

```text
nameserver 1.1.1.1
nameserver 1.0.0.1
```

## 7. Ver que DNS esta usando realmente el sistema

Para comprobar el resolvedor activo de verdad, usa:

```bash
nslookup debian.org
```

o:

```bash
dig debian.org
```

### Con `nslookup`

Fijate en estas lineas:

```text
Server:         1.1.1.1
Address:        1.1.1.1#53
```

### Con `dig`

Fijate en esta linea:

```text
;; SERVER: 1.1.1.1#53(1.1.1.1) (UDP)
```

Si aparece `1.1.1.1`, ese es el DNS que se esta usando en ese momento.

## 8. Verificar que el DNS secundario tambien funciona

Prueba cada servidor directamente:

```bash
dig debian.org @1.1.1.1
dig debian.org @1.0.0.1
```

Si ambos responden con `status: NOERROR`, los dos estan operativos.

## 9. Interpretacion de tu caso

Segun las pruebas realizadas:

- El DNS activo por defecto es `1.1.1.1`
- El DNS secundario `1.0.0.1` responde correctamente
- No hay evidencia de que Debian este usando otro DNS distinto

## 10. Resumen rapido

1. Identifica la interfaz con `ip -br addr`
2. Edita `/etc/network/interfaces`
3. Cambia `dhcp` por `static`
4. Define `address`, `gateway` y `dns-nameservers`
5. Reinicia `networking`
6. Verifica IP con `ip addr` e `ip route`
7. Verifica DNS real con `nslookup` o `dig`

## Ejemplo final completo

```ini
auto lo
iface lo inet loopback

auto ens18
iface ens18 inet static
    address 192.168.1.50/24
    gateway 192.168.1.1
    dns-nameservers 1.1.1.1 1.0.0.1
```
