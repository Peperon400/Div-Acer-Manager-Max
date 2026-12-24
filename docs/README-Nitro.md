# DAMX para Acer Nitro en CachyOS

Esta rama reúne las mejoras que preparé para mi Acer Nitro V15 ANV15-51 con la ayuda de **OpenAI Codex (ChatGPT)**. Codex me ayudó a diagnosticar el problema, implementar los cambios, probarlos y redactar esta documentación.

**Div Acer Manager Max (DAMX)** es obra de **PXDiv** y sus colaboradores. Consulte el repositorio original para instalar DAMX, conocer los equipos compatibles y seguir el desarrollo. [Proyecto original](https://github.com/PXDiv/Div-Acer-Manager-Max) · [Perfil de PXDiv](https://github.com/PXDiv)

## Cambios

- **Power & Performance** actualiza la selección cuando una tecla o una herramienta externa cambia el perfil. La interfaz consulta el perfil de Linux aproximadamente cada segundo.
- **Dashboard** muestra los GHz del núcleo lógico más rápido y la media de los núcleos lógicos disponibles. La tarjeta de NVIDIA muestra los GHz del núcleo gráfico y el uso medio de los últimos diez segundos. Las métricas se actualizan con el intervalo del Dashboard y muestran un guion cuando falta la lectura.
- **CachyOS EAC** dispone de un ajuste opcional de systemd para que DAMX detecte a tiempo los perfiles que expone el controlador `acer_wmi` incluido en el kernel.

## Compilar e instalar la interfaz

Con DAMX ya instalado, .NET SDK 9 y una copia de esta rama, compila desde el directorio raíz.

```bash
dotnet publish DivAcerManagerMax/DivAcerManagerMax.csproj \
  -c Release -r linux-x64 --self-contained true \
  -p:PublishSingleFile=true \
  -p:IncludeNativeLibrariesForSelfExtract=true \
  -p:IncludeAllContentForSelfExtract=true \
  -o ./publish
```

Si tu instalación de DAMX usa `/opt/damx/gui`, cierra la interfaz y sustituye su ejecutable. El comando guarda una copia numerada del anterior.

```bash
sudo install --backup=numbered -m 755 \
  ./publish/DivAcerManagerMax /opt/damx/gui/DivAcerManagerMax
```

El servicio del DAMX instalado sigue gestionando los controles de hardware. Abre DAMX desde el menú o con la tecla Nitro, si tu instalación tiene configurada esa tecla.

## Mantener Linuwu Sense tras actualizar el kernel de CachyOS

Si **Power & Performance** queda vacío después de actualizar el kernel, comprueba si Linuwu Sense está instalado para el kernel activo. Cuando falta el módulo `linuwu_sense`, DAMX puede identificar el equipo como `UNKNOWN` y ocultar los controles de ventiladores y el límite de carga.

En CachyOS con el kernel normal (`linux-cachyos`), instala DKMS y los encabezados del kernel si aún no los tienes. Luego instala el paquete de AUR con `paru`.

```bash
sudo pacman -S --needed dkms linux-cachyos-headers
paru -S linuwu-sense-dkms
```

Reinicia y comprueba la instalación, la carga del módulo y la detección en DAMX.

```bash
uname -r
dkms status
modinfo -F filename linuwu_sense
lsmod | grep '^linuwu_sense'
journalctl -b -u damx-daemon.service --no-pager
```

`dkms status` debe mostrar `linuwu-sense` como `installed` para el kernel activo. En el Nitro V15 ANV15-51 con `7.4.0-3-cachyos`, tras reiniciar el módulo se cargó y DAMX detectó `NITRO`, `thermal_profile`, `fan_speed` y `battery_limiter`.

DKMS intenta reconstruir el módulo en futuras actualizaciones si están instalados los encabezados del kernel correspondiente. Si una versión nueva del kernel requiere adaptar el controlador, puedes arrancar temporalmente con un kernel anterior o LTS que ya tenga el módulo instalado.

## Activar perfiles en CachyOS EAC

Instala el archivo opcional si tu kernel se identifica con el sufijo `-cachyos-eac` y DAMX deja vacío el panel de perfiles al arrancar.

```bash
sudo install -Dm644 docs/cachyos/10-eac-platform-profile.conf \
  /etc/systemd/system/damx-daemon.service.d/10-eac-platform-profile.conf
sudo systemctl daemon-reload
```

El ajuste se aplica la próxima vez que arranque el servicio y pasa de largo en el kernel normal. El control manual de los ventiladores en DAMX requiere un controlador que lo exponga, como Linuwu Sense.

## Capturas del equipo de pruebas

### CachyOS EAC

Capturas tomadas en el Acer Nitro V15 ANV15-51 con el kernel `7.3.9-1-cachyos-eac` y la compilación local de DAMX 1.0.2.

**Dashboard** con las frecuencias y las medias de CPU y GPU.

![Dashboard de DAMX en CachyOS EAC](capturas/eac-dashboard.webp)

**Power & Performance** con el perfil **Balanced** seleccionado.

![Perfiles de rendimiento de DAMX en CachyOS EAC](capturas/eac-perfiles.webp)

**System Settings** con el modelo del portátil y la función `thermal_profile` detectada.

![Información del sistema en DAMX con CachyOS EAC](capturas/eac-sistema.webp)

### CachyOS normal

Capturas tomadas en el mismo Acer Nitro V15 ANV15-51 con el kernel `7.3.9-1-cachyos`, Linuwu Sense y la compilación local de DAMX 1.0.2.

**Dashboard** con las frecuencias y las medias de CPU y GPU.

![Dashboard de DAMX con el kernel normal de CachyOS](capturas/normal-dashboard.webp)

**Power & Performance** con el perfil **Balanced** y los controles de velocidad de los ventiladores.

![Perfiles y controles de ventiladores con el kernel normal de CachyOS](capturas/normal-perfiles-ventiladores.webp)

**Battery Controls** con el límite de carga del 80 %, la calibración y la alimentación USB.

![Controles de batería de DAMX con el kernel normal de CachyOS](capturas/normal-bateria.webp)

**Keyboard Lighting** con el ajuste de apagado automático de la retroiluminación.

![Ajuste de retroiluminación del teclado de DAMX con el kernel normal de CachyOS](capturas/normal-teclado.webp)

**System Settings** con el modelo, la versión del controlador y las funciones detectadas.

![Información del sistema en DAMX con el kernel normal de CachyOS](capturas/normal-sistema.webp)

## Verificar los cambios

- Abre **Power & Performance** y cambia el perfil con un atajo ya configurado. La selección debería actualizarse en aproximadamente un segundo.
- En **Dashboard**, compara los GHz de NVIDIA con `nvidia-smi --query-gpu=clocks.gr --format=csv`. Los valores pueden variar entre muestras.
- En CachyOS EAC, consulta `uname -r` y revisa `journalctl -b -u damx-daemon.service` para comprobar que DAMX detectó la función `thermal_profile`.

## Equipo de pruebas

Las pruebas de esta rama se realizaron únicamente en mi **Acer Nitro V15 ANV15-51**.

| Componente | Especificación |
| --- | --- |
| Procesador | Intel Core i5-13420H de 13.ª generación |
| Gráfica integrada | Intel UHD Graphics |
| Gráfica dedicada | NVIDIA GeForce RTX 4050 Laptop GPU |
| Memoria | 32 GB DDR5 |
| Sistema | CachyOS con KDE Plasma en Wayland |
| Kernels probados | `7.3.9-1-cachyos` y `7.3.9-1-cachyos-eac` |

En las pruebas de la interfaz sin sesión gráfica se usaron lecturas reales de la CPU y muestras de NVIDIA simuladas. El ajuste EAC se comprobó también en un arranque real. DAMX detectó `thermal_profile` al iniciar y recibió cambios a Silencioso, Equilibrado y Rendimiento.
