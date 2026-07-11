# 🖥️ DashMachine Dashboard: Tu panel de control personalizable en Docker

[![GitHub](https://img.shields.io/badge/GitHub-Repositorio-blue)](https://github.com/JLalib/dashlit-docker)
[![DashMachine](https://img.shields.io/badge/Docker-Imagen-blue)](https://hub.docker.com/r/linuxserver/dashmachine)
[![License](https://img.shields.io/badge/Licencia-MIT-green)](https://github.com/JLalib/dashlit-docker/blob/main/LICENSE)

## 📋 Descripción general

DashMachine es un tablero (dashboard) web auto-hospedado diseñado para organizar y acceder rápidamente a tus aplicaciones, servicios y enlaces favoritos. Con una interfaz moderna y altamente personalizable, te permite crear un punto de acceso centralizado para todo tu homelab o entorno de self-hosting.

Esta solución utiliza la imagen oficial de LinuxServer.io para DashMachine, proporcionando una instalación sencilla y mantenible mediante Docker Compose.

## ✨ Características principales

- **Interfaz moderna y responsiva**: Diseño limpio y adaptable a cualquier dispositivo
- **Altamente personalizable**: Fácil de configurar mediante archivos YAML o interfaz web
- **Soporte para iconos y fondos personalizados**: Añade tu propio estilo al dashboard
- **Integración con servicios**: Enlaces directos a tus aplicaciones self-hosted (Portainer, Heimdall, etc.)
- **Temas claros y oscuros**: Adapta la apariencia según tus preferencias
- **Actualizaciones sencillas**: Con Watchtower o manualmente mediante Docker Compose
- **Imagen oficial de LinuxServer.io**: Máxima confiabilidad y seguridad
- **Reinicio automático**: Política de reinicio `unless-stopped` para alta disponibilidad

## 📋 Requisitos del sistema

- Docker Engine (versión 20.10 o superior)
- Docker Compose (v2 recomendado)
- Al menos 512MB de RAM disponibles
- Espacio en disco según tus necesidades de almacenamiento de configuración
- Puerto 5000 libre para la interfaz web (personalizable)

## 🐳 Instalación

### Docker Compose (Recomendado)

Crea un archivo `docker-compose.yml` con el siguiente contenido:

```yaml
version: "3.8"

services:
  dashlit:
    image: lscr.io/linuxserver/dashmachine:latest
    container_name: dashlit
    restart: unless-stopped
    ports:
      - "5000:5000"
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Madrid
    volumes:
      - /ruta/a/tus/archivos:/config
      - /ruta/a/tus/iconos:/icons
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000"]
      interval: 30s
      timeout: 10s
      retries: 5
```

Luego, inicia el servicio:

```bash
docker compose up -d
```

## ⚙️ Configuración

### Variables de entorno principales

| Variable | Valor por defecto | Descripción |
|----------|------------------|-------------|
| `PUID` | `1000` | ID de usuario para permisos de volumen |
| `PGID` | `1000` | ID de grupo para permisos de volumen |
| `TZ` | `Europe/Madrid` | Zona horaria (ej: `America/New_York`) |

### Configuración avanzada

- **Personalización de rutas**: Modifica las rutas de los volúmenes (`/config` y `/icons`) si necesitas almacenarlos en ubicaciones específicas.
- **Puertos personalizados**: Cambia el mapeo de puertos (ej: `"8080:5000"`) si el puerto 5000 está en uso.
- **Variables adicionales**: DashMachine soporta variables de entorno adicionales para configurar aspectos como el idioma, el tema predeterminado, etc. Consulta la [documentación de LinuxServer.io/DashMachine](https://github.com/linuxserver/docker-dashmachine) para la lista completa.
- **Actualizaciones**: Para actualizar a la última versión, ejecuta `docker compose pull` seguido de `docker compose up -d`.

## 🚀 Primeros pasos

1. **Levantar el contenedor**
   ```bash
   docker compose up -d
   ```

2. **Verificar que está funcionando**
   ```bash
   docker compose logs -f
   ```
   Deberías ver mensajes indicando que:
   - El contenedor dashlit se ha iniciado correctamente
   - La aplicación está escuchando en el puerto 5000

3. **Acceder al panel de control**
   - Abre tu navegador y navega a `http://[IP de tu servidor]:5000`
   - En el primer acceso, serás guiado através de un asistente de configuración inicial para crear tu tablero
   - Añade tus enlaces, aplicaciones y widgets según tus necesidades

## 💡 Casos de uso

- **Panel de control del homelab**: Centraliza el acceso a todos tus servicios self-hosted (Portainer, Watchtower, etc.)
- **Inicio rápido**: Usa como página de inicio en tu navegador para acceder rápidamente a tus sitios y herramientas favoritas
- **Dashboard de monitoreo**: Combina con herramientas como Grafana o Uptime Kuma para mostrar métricas en tiempo real
- **Compartir recursos**: Crea tableros temáticos para diferentes proyectos o miembros de la familia
- **Acceso remoto**: Accede a tus enlaces importantes desde cualquier lugar mediante una interfaz web segura

## 🔒 HTTPS con Caddy (acceso remoto seguro)

Si deseas acceder a tu instancia de DashMachine desde fuera de tu red local de forma segura, puedes usar Caddy para obtener un certificado gratuito de Let's Encrypt.

### Configuración Caddyfile (ejemplo)
```caddy
dash.tudominio.com {
    reverse_proxy localhost:5000
    encode gzip
}
```

> **⚠️ Importante**: DashMachine no tiene autenticación incorporada en la capa de red. Si expones el servicio públicamente, considera:
> 1. Añadir autenticación en tu proxy inverso (Caddy/Nginx)
> 2. Limitar el acceso por IP o rango de IPs
> 3. Usar fail2ban para proteger contra ataques de fuerza bruta
> 4. Cambiar los puertos por defecto si lo deseas
> 5. Siempre usar contraseñas fuertes para cualquier servicio que integres

### Acceso remoto seguro
1. Configura Caddy con tu dominio.
2. HTTPS se habilita automáticamente con Let's Encrypt.
3. Accede desde cualquier lugar: `https://dash.tudominio.com`
4. Inicia sesión con tus credenciales de DashMachine (si configuraste autenticación) o directamente si la dejaste abierta (no recomendado para producción).

## 🔌).

## 🛠️ Gestión y mantenimiento

### Ver registros
```bash
docker compose logs -f
```

### Copia de seguridad de configuración
```bash
# Solo necesitas respaldar el docker-compose.yml y .env si lo usas
cp docker-compose.yml /ruta/de/backup/
# Para respaldar la configuración real de DashMachine, copia el volumen /config
cp -r /ruta/a/tus/archivos /ruta/de/backup/dashlane-config/
```

### Actualizar a la última versión
```bash
docker compose pull
docker compose up -d
```

### Reiniciar servicios
```bash
docker compose restart
```

### Ver estado de salud
```bash
docker compose ps
```

### Copia de seguridad de la configuración de DashMachine
```bash
# Detiene el contenedor si es necesario
docker compose stop dashlit
# Copia la configuración
cp -r /ruta/a/tus/archivos /ruta/de/backup/dashlane-config-$(date +%Y%m%d)
# Reinicia el contenedor
docker compose start dashlit
```

## 📝 Licencia

Este proyecto se basa en [linuxserver/dashmachine](https://hub.docker.com/r/linuxserver/dashmachine) que está disponible bajo los términos de la licencia de LinuxServer.io. La configuración y documentación proporcionada aquí está bajo la [MIT License](https://github.com/JLalib/dashlit-docker/blob/main/LICENSE).

---

> ✨ **Nota**: Este repositorio contiene la configuración Docker y documentación extraída del tutorial de Genbyte: [DashMachine: Tu panel de control personalizable en Docker](https://genbyte.blogspot.com/2026/07/dashmachine-tu-panel-de-control-personalizable-en-docker.html)