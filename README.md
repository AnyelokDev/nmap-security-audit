# Laboratorio de escaneo y análisis de vulnerabilidades con Nmap y Nessus

Laboratorio académico del **Técnico en Servicios de Seguridad Informática** (Fundación Politécnico
Minuto de Dios, TECMD), materia **Monitoreo de la Seguridad Informática**. El objetivo es aprender
a usar Nmap, Wireshark y Nessus y a interpretar sus resultados.

## Contexto y alcance

* **Laboratorio propio:** Kali Linux y Metasploitable 2 (una máquina vulnerable a propósito) en una
  red NAT de VirtualBox. Aquí se hicieron el descubrimiento de hosts, los escaneos de puertos,
  versiones y UDP, y el escaneo autenticado con Nessus.
* **Servidores web públicos:** se consultaron 10 sitios conocidos para observar cómo responde una
  infraestructura protegida por CDN y WAF. `www.google.com` se usó además para estudiar el
  handshake TCP y el escaneo SYN. En el escaneo por lotes con Nmap se revisaron los puertos 15 a 85, con detección
  de versión y de sistema operativo. Con Nessus solo se obtuvieron resultados de dos de ellos, por
  el límite de la licencia educativa.
* **Solo reconocimiento y análisis:** la práctica no incluyó explotación, acceso a sistemas ajenos
  ni denegación de servicio.

## Qué se practicó

| Tema | Herramienta |
|---|---|
| Descubrimiento de hosts en la red local | Nmap (`-sP`) |
| Puertos, versiones y servicios UDP en Metasploitable 2 | Nmap (`-sV`, `-sU -F`) |
| Three-way handshake y respuesta de un puerto cerrado | Nmap (`-sT`) y Wireshark |
| Escaneo SYN | Nmap (`-sS`) |
| Escaneo por lotes con reporte HTML | Nmap (`-iL`, `-oX`) y `xsltproc` |
| Análisis de vulnerabilidades y comparación con Nmap | Nessus Essentials |

## Resultados principales

* En Metasploitable 2, el escaneo autenticado de Nessus encontró **9 vulnerabilidades críticas y
  7 altas**.
* En los servidores públicos, las CDN y los balanceadores ocultan el sistema operativo real: Nmap
  identifica el servicio de borde, no el servidor de origen.
* Nmap muestra qué está expuesto; Nessus lo relaciona con vulnerabilidades conocidas (CVE) y su
  gravedad.

## Archivos del repositorio

* `docs/`: informe completo en PDF, con procedimiento, capturas y análisis.
* `reports/`: reportes HTML generados a partir de Nmap (TCP y UDP).
* `scripts/ejecutar_escaneo.sh`: automatiza el escaneo y la conversión a HTML. Usa el modo rápido
  (`-F`), así que sus puertos no coinciden exactamente con los del informe (`-p 15-85`).
* `targets/servidores.txt`: lista de servidores de la práctica.

## Uso responsable

Si quieres repetir el laboratorio, cambia `targets/servidores.txt` por máquinas tuyas, por
Metasploitable 2 o por [`scanme.nmap.org`](http://scanme.nmap.org/), el servidor que el proyecto
Nmap ofrece para practicar. Escanea solo sistemas propios o para los que tengas autorización.

```bash
./scripts/ejecutar_escaneo.sh tcp   # puertos TCP comunes y versiones
./scripts/ejecutar_escaneo.sh udp   # puertos UDP comunes (pide sudo)
```

## Licencia

Distribuido bajo licencia MIT. Ver [`LICENSE`](LICENSE).
