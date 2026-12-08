# Atalaya

App de escritorio para Windows que sirve para vigilar y controlar servidores Linux por SSH, sin instalar nada en ellos.

## Descarga

Descarga el último `Atalaya_x.y.z_x64-setup.exe` desde **[Releases](../../releases/latest)** y ejecútalo.

- **Requisitos:** Windows 10 u 11 de 64 bits. Si falta WebView2, el instalador lo descarga.
- **Aviso de Windows:** el instalador no está firmado, así que SmartScreen puede mostrar «Windows protegió su PC». Pulsa **Más información → Ejecutar de todas formas**.

## Qué hace

- **Panel en vivo:** CPU, RAM, disco, red, carga y temperatura.
- **Historial y alertas:** historial de métricas (guardado en tu PC) y alertas configurables.
- **Servicios:** contenedores y stacks de Docker y unidades systemd, con logs en vivo.
- **Web:** sitios y certificados de Caddy.
- **Sistema:** procesos, uso de disco por carpeta, paquetes y actualizaciones.
- **Red y seguridad:** puertos, fail2ban, accesos SSH, firewall y Tailscale.
- **Herramientas:** explorador de archivos (SFTP), terminal SSH y comandos guardados.

## Privacidad

- **Conexiones:** Atalaya solo se conecta a los servidores que añades, por SSH.
- **Tus datos:** no envía nada a terceros ni tiene telemetría. Tu clave privada se lee desde su ubicación en tu PC y nunca se copia ni se sube.
- **Confirmaciones:** todo lo que cambia algo en un servidor pide confirmación y muestra el comando exacto antes de ejecutarlo.

El código fuente no es público; este repositorio solo publica los instaladores.
