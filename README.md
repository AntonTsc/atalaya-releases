<p align="center">
  <img src="assets/icon.png" width="96" alt="Icono de Atalaya">
</p>

<h1 align="center">Atalaya</h1>

<p align="center">
  <b>Monitorización y administración de servidores Linux desde Windows y Android.</b><br>
  Conexión por SSH, sin agentes en el servidor.
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Última versión" src="https://img.shields.io/github/v/release/AntonTsc/atalaya-releases?style=flat-square&label=versi%C3%B3n&color=1f1f23&labelColor=0b0b0c"></a>
  <a href="../../releases"><img alt="Descargas" src="https://img.shields.io/github/downloads/AntonTsc/atalaya-releases/total?style=flat-square&label=descargas&color=1f1f23&labelColor=0b0b0c"></a>
  <img alt="Windows 10 y 11" src="https://img.shields.io/badge/Windows-10%20%C2%B7%2011-1f1f23?style=flat-square&labelColor=0b0b0c">
  <img alt="Android 7 o superior" src="https://img.shields.io/badge/Android-7%2B-1f1f23?style=flat-square&labelColor=0b0b0c">
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Descargar para Windows" src="https://img.shields.io/badge/Descargar_para_Windows-ececea?style=for-the-badge&labelColor=ececea"></a>
  <a href="../../releases?q=%22Atalaya+para+Android%22&expanded=true"><img alt="Descargar para Android" src="https://img.shields.io/badge/Descargar_para_Android-ececea?style=for-the-badge&labelColor=ececea"></a>
</p>

<br>

<p align="center">
  <img src="assets/panel.png" width="920" alt="Panel principal de Atalaya">
</p>

<br>

## ✦ Funciones

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Panel</h3>
      CPU, RAM, red, carga, temperatura y almacenamiento en tiempo real.
    </td>
    <td width="33%" valign="top">
      <h3>Métricas y alertas</h3>
      Historial de hasta 30 días y alertas configurables.
    </td>
    <td width="33%" valign="top">
      <h3>Servicios</h3>
      Docker, Docker Compose y systemd, con logs en vivo.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Web</h3>
      Sitios y certificados TLS de Caddy.
    </td>
    <td valign="top">
      <h3>Red y seguridad</h3>
      Puertos, fail2ban, accesos SSH, firewall y Tailscale.
    </td>
    <td valign="top">
      <h3>Sistema</h3>
      Procesos, disco, paquetes y tareas programadas.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Archivos</h3>
      Explorador SFTP.
    </td>
    <td valign="top">
      <h3>Terminal</h3>
      Terminal SSH integrada.
    </td>
    <td valign="top">
      <h3>Multiservidor</h3>
      Varios servidores, con importación desde <code>~/.ssh/config</code> en Windows.
    </td>
  </tr>
</table>

## ✦ Seguridad y privacidad

- Sin agentes ni puertos adicionales en el servidor.
- En Windows, la clave privada se usa desde su ubicación local y nunca se copia.
- En Android, cada dispositivo crea su propia clave en el almacén seguro del sistema, de donde no se puede exportar.
- Bloqueo de la aplicación móvil con huella, cara o PIN.
- Sin telemetría ni envío de datos a terceros.
- Confirmación previa de cualquier acción que modifique el servidor.
- Modo de solo lectura por servidor.

## ✦ Instalación

### Windows

Descarga `Atalaya_x.y.z_x64-setup.exe` desde la **[última versión](../../releases/latest)** y ejecútalo. Las actualizaciones se instalan encima de la versión anterior.

<details>
<summary><b>Aviso de Windows SmartScreen</b></summary>
<br>
El instalador no está firmado digitalmente. Si aparece «Windows protegió su PC», pulsa <b>Más información → Ejecutar de todas formas</b>.
</details>

### Android

1. Descarga `Atalaya_x.y.z_android.apk` desde las **[versiones para Android](../../releases?q=%22Atalaya+para+Android%22&expanded=true)** y ábrelo en el dispositivo.
2. Copia la clave pública que muestra la aplicación.
3. En Atalaya para Windows, abre **Seguridad → Claves autorizadas → Autorizar móvil** y pégala.
4. En el dispositivo, pulsa **Añadir servidor**.

<details>
<summary><b>Autorizar el dispositivo sin Atalaya para Windows</b></summary>
<br>
Añade la clave pública como una línea nueva en <code>~/.ssh/authorized_keys</code> del usuario con el que te conectas.
</details>

### Requisitos

- Windows 10 u 11 de 64 bits, o Android 7 o superior de 64 bits.
- Servidores Linux con acceso SSH por clave. Los usuarios distintos de <code>root</code> necesitan <code>sudo</code> sin contraseña.

<br>

<p align="center"><sub>Este repositorio publica únicamente los instaladores.</sub></p>
