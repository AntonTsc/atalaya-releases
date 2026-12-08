<p align="center">
  <img src="assets/icon.png" width="96" alt="Icono de Atalaya">
</p>

<h1 align="center">Atalaya</h1>

<p align="center">
  <b>Vigila y controla tus servidores Linux desde Windows.</b><br>
  Todo por SSH, sin instalar nada en el servidor.
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Última versión" src="https://img.shields.io/github/v/release/AntonTsc/atalaya-releases?style=flat-square&label=versi%C3%B3n&color=1f1f23&labelColor=0b0b0c"></a>
  <a href="../../releases"><img alt="Descargas" src="https://img.shields.io/github/downloads/AntonTsc/atalaya-releases/total?style=flat-square&label=descargas&color=1f1f23&labelColor=0b0b0c"></a>
  <img alt="Windows 10 y 11" src="https://img.shields.io/badge/Windows-10%20%C2%B7%2011-1f1f23?style=flat-square&labelColor=0b0b0c">
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Descargar para Windows" src="https://img.shields.io/badge/Descargar_para_Windows-ececea?style=for-the-badge&labelColor=ececea"></a>
</p>

<br>

<p align="center">
  <img src="assets/panel.png" width="920" alt="Panel principal de Atalaya: CPU, RAM, red, carga y almacenamiento en vivo">
</p>

<br>

## ✦ Qué puedes hacer

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Panel en vivo</h3>
      CPU por núcleo, RAM, red, carga, temperatura y discos al momento. Puedes elegir qué widgets ver en cada servidor.
    </td>
    <td width="33%" valign="top">
      <h3>Historial y alertas</h3>
      Gráficas de hasta 30 días guardadas en tu PC. Avisos cuando la CPU, la RAM o el disco se disparan, cae un contenedor o caduca un certificado.
    </td>
    <td width="33%" valign="top">
      <h3>Servicios</h3>
      Contenedores y stacks de Docker y unidades de systemd: arrancar, parar, reiniciar y ver los logs en vivo.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Web y certificados</h3>
      Sitios de Caddy, adónde apunta cada uno y cuántos días le quedan a cada certificado TLS.
    </td>
    <td valign="top">
      <h3>Red y seguridad</h3>
      Puertos abiertos y su alcance, fail2ban, intentos de acceso por SSH, reglas del firewall y Tailscale.
    </td>
    <td valign="top">
      <h3>Sistema</h3>
      Procesos, uso de disco por carpeta, paquetes y actualizaciones, timers y tareas de cron.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Archivos</h3>
      Explorador SFTP: navega, edita, sube arrastrando desde Windows y descarga.
    </td>
    <td valign="top">
      <h3>Terminal</h3>
      Terminal SSH integrada, con varias pestañas por servidor.
    </td>
    <td valign="top">
      <h3>Varios servidores</h3>
      Añade todos los que quieras e impórtalos de tu <code>~/.ssh/config</code>. Cambias de uno a otro con <code>Ctrl+1…9</code>.
    </td>
  </tr>
</table>

## ✦ Tus servidores, tus datos

- **Sin agentes** ni puertos nuevos: Atalaya usa la conexión SSH que ya tienes.
- **Tu clave privada** se lee desde su ubicación en tu PC y nunca se copia ni se sube.
- **Nada sale de tu PC:** Atalaya no tiene telemetría ni envía datos a terceros.
- **Antes de cambiar algo**, te enseña el comando exacto y te pide confirmación. Lo más delicado obliga a escribir el nombre para confirmar.
- **Modo solo lectura** por servidor, para mirar sin riesgo.

## ✦ Instalación

1. Descarga `Atalaya_x.y.z_x64-setup.exe` desde la **[última versión](../../releases/latest)**.
2. Ejecútalo. Si ya tenías Atalaya, instálalo encima: se conservan tus servidores y tu historial.

<details>
<summary><b>Windows dice «Windows protegió su PC»</b></summary>
<br>
El instalador todavía no está firmado digitalmente, así que SmartScreen avisa la primera vez. Pulsa <b>Más información → Ejecutar de todas formas</b>.
</details>

<details>
<summary><b>Requisitos</b></summary>
<br>

- Windows 10 u 11 de 64 bits. Si falta WebView2, el instalador lo descarga.
- Servidores Linux con SSH y acceso por clave. Si el usuario no es <code>root</code>, necesita <code>sudo</code> sin contraseña (como <code>ubuntu</code> en Oracle Cloud).
</details>

<br>

<p align="center"><sub>El código fuente no es público; este repositorio solo publica los instaladores.</sub></p>
