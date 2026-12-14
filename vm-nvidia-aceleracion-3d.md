# Aceleración 3D en máquinas virtuales QEMU/KVM con una NVIDIA en el host

Si tu PC tiene una gráfica **NVIDIA** y usas **QEMU/KVM con libvirt y virt-manager**, lo normal es que tus máquinas virtuales Linux vayan **sin aceleración 3D**: el escritorio de la VM pinta todo con la CPU, las ventanas se rompen al moverlas y el scroll deja restos.

Esta guía explica por qué pasa y cómo dejarlo funcionando, paso a paso, tal como lo resolví en la VM de la serie *Gentoo blindado*. Vale para cualquier distribución en el host y para cualquier Linux con Wayland o X11 dentro de la VM.

> Probado con: host Gentoo, KDE Plasma 6 en Wayland, NVIDIA RTX 5090 con el driver propietario (módulo abierto), QEMU con virglrenderer, libvirt y virt-manager. VM con Gentoo y KDE Plasma 6 en Wayland.

---

## Índice

1. [Por qué con VMware sí y con QEMU no](#por-qué-con-vmware-sí-y-con-qemu-no)
2. [Síntomas](#síntomas)
3. [Diagnóstico: ¿tiene 3D tu VM?](#diagnóstico-tiene-3d-tu-vm)
4. [Cómo funciona el 3D en QEMU (virgl)](#cómo-funciona-el-3d-en-qemu-virgl)
5. [Paso 1: QEMU con soporte 3D en el host](#paso-1-qemu-con-soporte-3d-en-el-host)
6. [Paso 2: dejar que QEMU use la NVIDIA](#paso-2-dejar-que-qemu-use-la-nvidia)
7. [Paso 3: la configuración de la VM](#paso-3-la-configuración-de-la-vm)
8. [Paso 4: dentro de la VM](#paso-4-dentro-de-la-vm)
9. [Paso 5: virt-manager](#paso-5-virt-manager)
10. [Comprobar que funciona](#comprobar-que-funciona)
11. [Errores y soluciones](#errores-y-soluciones)
12. [Compartir archivos y portapapeles](#compartir-archivos-y-portapapeles)
13. [Otras opciones](#otras-opciones)

---

## Por qué con VMware sí y con QEMU no

**VMware** trae su propia gráfica virtual (SVGA) y su propio driver dentro de la VM (`vmwgfx`). Todo es de la misma casa, y VMware se encarga de traducir el 3D a tu gráfica real, sea de la marca que sea.

**QEMU** usa piezas libres: la gráfica virtual **virtio-gpu**, el traductor **virglrenderer** en el host y **Mesa** dentro de la VM. Para que el 3D llegue a tu gráfica, QEMU tiene que abrir la gráfica del host con **EGL**, y para enseñarte la imagen, **virt-manager** tiene que recibirla y pintarla. Con AMD e Intel, que usan Mesa en el host, todo encaja a la primera. Con **NVIDIA**, que usa su driver propietario, fallan varias piezas a la vez, y cada una da un error distinto. Por eso mucha gente piensa que "con NVIDIA no se puede".

Sí se puede. Hay que ir por partes.

---

## Síntomas

- Al **arrastrar una ventana**, las letras se parten o la ventana deja trozos por el camino.
- Al **hacer scroll**, se quedan restos arriba o abajo.
- El escritorio va **lento** y la CPU del host sube mucho al mover cosas.
- En **Info del sistema** (o `glxinfo`), el renderizador es **llvmpipe**: eso es OpenGL por software, con la CPU.
- A **pantalla completa** va todavía peor.

---

## Diagnóstico: ¿tiene 3D tu VM?

Dentro de la VM, en una terminal **del escritorio** (no por SSH, que no tiene pantalla):

```sh
glxinfo -B | grep -E 'renderer|Accelerated'
sudo dmesg | grep features
```

`glxinfo` viene en el paquete `mesa-progs` (Gentoo: `x11-apps/mesa-progs`; Debian/Ubuntu: `mesa-utils`; Arch: `mesa-utils`).

| Resultado | Qué significa |
|---|---|
| `renderer: llvmpipe` | Sin 3D: pinta la CPU |
| `renderer: virgl (…)` y `Accelerated: yes` | Con 3D por la gráfica del host |
| `[drm] features: -virgl` | La gráfica virtual **no ofrece** 3D: el problema está en el host |
| `[drm] features: +virgl` | La gráfica virtual sí ofrece 3D |

Si sale `-virgl`, no sirve de nada tocar Mesa dentro de la VM: el problema está en cómo QEMU crea la gráfica. Sigue con los pasos del host.

---

## Cómo funciona el 3D en QEMU (virgl)

```
Programa en la VM ─► Mesa (driver virgl) ─► virtio-gpu ─► QEMU ─► virglrenderer ─► EGL ─► tu GPU
                                                                                         │
                                         virt-manager ◄── SPICE ◄────── imagen final ◄───┘
```

Tienen que funcionar **dos cosas** por separado:

1. **El 3D:** QEMU traduce las órdenes de la VM a tu gráfica real, con virglrenderer y EGL.
2. **La imagen:** el resultado tiene que llegar a la ventana de virt-manager.

Con AMD/Intel, las dos van por el **camino directo**: SPICE con OpenGL (`gl enable='yes'`), sin copias. Con **NVIDIA en Wayland**, el camino directo deja el visor **en negro**. La solución es separarlas: **egl-headless** hace el 3D con tu gráfica, y la pantalla SPICE normal lo enseña.

---

## Paso 1: QEMU con soporte 3D en el host

QEMU tiene que estar compilado con OpenGL, virglrenderer y SPICE.

**Gentoo:**

```sh
emerge -pv app-emulation/qemu | grep -oE '(-)?(virgl|opengl|spice)\b' | sort -u
```

Tienen que salir `opengl`, `virgl` y `spice` **sin** el menos delante. Si no:

```sh
echo "app-emulation/qemu opengl virgl spice" | sudo tee /etc/portage/package.use/qemu
sudo emerge -1 app-emulation/qemu
```

**Otras distros:** los paquetes completos suelen traerlo (Arch: `qemu-full`; Debian/Ubuntu: `qemu-system-x86` con `qemu-system-gui` y `virglrenderer`; Fedora: `qemu-kvm` y `virglrenderer`). Compruébalo con el comando de abajo.

**En cualquier distro**, comprueba que existe la gráfica virtual con 3D:

```sh
qemu-system-x86_64 -device help 2>/dev/null | grep -i 'virtio-vga'
```

Tiene que aparecer **`virtio-vga-gl`**. Si solo sale `virtio-vga`, tu QEMU no tiene el módulo de virgl.

---

## Paso 2: dejar que QEMU use la NVIDIA

libvirt ejecuta cada VM **encerrada**: con su propio `/dev`, en el que solo están los dispositivos de una lista. El nodo de render de la gráfica (`/dev/dri/renderD128`) lo añade solo, pero el driver de NVIDIA necesita **además** sus propios dispositivos. Sin ellos, la VM no arranca y sale:

```
egl: eglInitialize failed: EGL_NOT_INITIALIZED
egl: render node init failed
```

Mira qué dispositivos tienes:

```sh
ls -l /dev/nvidia* /dev/dri/renderD*
sudo grep -nE '^\s*(user|group|cgroup_device_acl)' /etc/libvirt/qemu.conf
```

Añade al final de **`/etc/libvirt/qemu.conf`**, quitando los de NVIDIA que no te hayan salido en el `ls`:

```
cgroup_device_acl = [
    "/dev/null", "/dev/full", "/dev/zero",
    "/dev/random", "/dev/urandom",
    "/dev/ptmx", "/dev/kvm", "/dev/userfaultfd",
    "/dev/nvidiactl", "/dev/nvidia0", "/dev/nvidia-modeset",
    "/dev/dri/renderD128"
]
```

- Las primeras líneas son las que libvirt permite **por defecto**. Hay que mantenerlas, porque esta lista **sustituye** a la de serie.
- Si ya tenías una línea `cgroup_device_acl` sin comentar, edita esa en vez de añadir otra.
- Si tienes **dos gráficas**, tu NVIDIA puede ser `renderD129`. Mira cuál es con `ls -l /dev/dri/by-path/`.

**Permisos:** los dispositivos de NVIDIA suelen ser solo del grupo **`video`**. Si en el `grep` sale `user = "qemu"` (o no sale ninguna línea `user`, y tu distro usa un usuario propio para QEMU), mete ese usuario en el grupo:

```sh
sudo usermod -aG video qemu
```

Si sale `user = "root"`, funciona, pero es menos seguro: si alguien encontrara un fallo en QEMU desde dentro de una VM, saldría al host **como root**. No hace falta: lo recomendable es dejar el usuario por defecto (en Gentoo, `qemu`), comentando o borrando las líneas `user` y `group` de `qemu.conf`, y darle a ese usuario solo el grupo `video` con el `usermod` de arriba. Después, `sudo systemctl restart libvirtd` y comprueba que la VM sigue arrancando.

Reinicia libvirt:

```sh
sudo systemctl restart libvirtd
```

---

## Paso 3: la configuración de la VM

Con la VM **apagada** (los cambios no se aplican a una VM encendida, ni reiniciándola desde dentro):

```sh
virsh -c qemu:///system shutdown NOMBRE_VM
sudo env EDITOR=nano virsh edit NOMBRE_VM
```

> `sudo` borra tus variables de entorno. Sin el `env EDITOR=nano`, `virsh edit` intenta abrir `vi`, y si no lo tienes, falla.

### La gráfica virtual

```xml
<video>
  <model type='virtio' heads='1' primary='yes'>
    <acceleration accel3d='yes'/>
  </model>
</video>
```

- **`accel3d='yes'`**: activa el 3D.
- **Quita `device='virtio-vga'`** de la línea `<model>` si lo tienes. Con él, libvirt puede seguir creando la gráfica **sin 3D** aunque pongas `accel3d`. La línea `<address …>` puedes dejarla.

### La pantalla

**Con NVIDIA en el host:**

```xml
<graphics type='spice' autoport='yes' listen='127.0.0.1'>
  <listen type='address' address='127.0.0.1'/>
  <image compression='off'/>
  <streaming mode='all'/>
</graphics>
<graphics type='egl-headless'>
  <gl rendernode='/dev/dri/renderD128'/>
</graphics>
```

| Línea | Para qué |
|---|---|
| `graphics type='spice'` | La pantalla de siempre, la que abre virt-manager |
| `image compression='off'` | Sin compresión: evita los bordes de trozos al mover ventanas. Va por la red interna del PC, hay ancho de banda de sobra |
| `streaming mode='all'` | Lo que se mueve va como vídeo continuo: más fluido. La ventana se ve algo borrosa mientras la arrastras y nítida al soltarla |
| `graphics type='egl-headless'` | QEMU hace el 3D con tu NVIDIA en segundo plano |

> Con `streaming mode='off'` va **muy lento**: cada cambio se manda como imagen completa.

**Con AMD o Intel en el host** (el camino directo, más rápido):

```xml
<graphics type='spice'>
  <listen type='none'/>
  <gl enable='yes' rendernode='/dev/dri/renderD128'/>
</graphics>
```

Con `listen type='none'`, `virt-viewer` solo se conecta con `--attach`: `virt-viewer --attach -c qemu:///system NOMBRE_VM`.

### Ratón y agentes

Comprueba que la VM tiene estos dispositivos (virt-manager suele ponerlos solo):

```xml
<input type='tablet' bus='usb'/>
<channel type='spicevmc'>
  <target type='virtio' name='com.redhat.spice.0'/>
</channel>
<channel type='unix'>
  <target type='virtio' name='org.qemu.guest_agent.0'/>
</channel>
```

### Borrar la caché de libvirt y arrancar

libvirt guarda en caché lo que sabe hacer QEMU. Si cambiaste QEMU, bórrala:

```sh
sudo rm -f /var/cache/libvirt/qemu/capabilities/*.xml
sudo systemctl restart libvirtd
virsh -c qemu:///system start NOMBRE_VM
sudo grep -oE 'virtio-vga[-a-z]*' /var/log/libvirt/qemu/NOMBRE_VM.log | tail -n 1
```

El último comando tiene que devolver **`virtio-vga-gl`**. Si devuelve `virtio-vga`, la gráfica sigue sin 3D: revisa el `device=` del paso anterior.

---

## Paso 4: dentro de la VM

### Mesa con el driver virgl

La VM necesita Mesa con el driver de **virtio-gpu**:

- **Gentoo:** `VIDEO_CARDS="virgl"` en `make.conf`, y compilar `media-libs/mesa`. Si usas binarios de otra máquina con otra gráfica, Mesa se compilará en la VM, porque no coinciden: es lo correcto.
- **Otras distros:** viene en el Mesa de siempre.

Comprueba que está el driver:

```sh
ls /usr/lib*/dri/ | grep -i virtio
```

Tiene que salir `virtio_gpu_dri.so`.

### Agentes de SPICE y de QEMU

| Distro | Paquetes |
|---|---|
| Gentoo | `app-emulation/spice-vdagent app-emulation/qemu-guest-agent` |
| Arch | `spice-vdagent qemu-guest-agent` |
| Debian / Ubuntu | `spice-vdagent qemu-guest-agent` |
| Fedora | `spice-vdagent qemu-guest-agent` |

```sh
sudo systemctl enable --now spice-vdagentd qemu-guest-agent
```

Y cierra la sesión gráfica y vuelve a entrar.

- **spice-vdagent**: sin él, el ratón va en modo relativo, **con retraso**, y las ventanas parecen **engancharse** al arrastrarlas. Con él, el ratón va pegado al tuyo, y además puedes **copiar y pegar** entre el host y la VM.
- **qemu-guest-agent**: `virsh shutdown` apaga siempre de forma limpia, y el host puede consultar la VM.

En el host, los dos canales tienen que salir **connected**:

```sh
sudo virsh dumpxml NOMBRE_VM | grep "state="
```

### KDE Plasma (KWin)

KWin, para ahorrar trabajo, solo redibuja las zonas que cree que han cambiado. Con virtio-gpu esa cuenta falla y quedan **restos de ventanas**. Haz que redibuje la pantalla entera, como tu usuario:

```sh
mkdir -p ~/.config/environment.d
echo 'KWIN_USE_BUFFER_AGE=0' > ~/.config/environment.d/kwin-vm.conf
```

Cierra la sesión y vuelve a entrar. Compruébalo con `systemctl --user show-environment | grep KWIN`.

> **No uses `KWIN_FORCE_SW_CURSOR=1`.** Quita un cuadro negro que a veces sale alrededor del puntero, pero dibuja el puntero dentro de la imagen, y entonces va **con retraso**: verás tu puntero y el de la VM separados. Con el agente de SPICE instalado, el cuadro negro no suele salir.

Opcional, menos animaciones (cada una son fotogramas extra que hacen todo el viaje):

```sh
kwriteconfig6 --file kdeglobals --group KDE --key AnimationDurationFactor 0
kwriteconfig6 --file kwinrc --group Plugins --key blurEnabled false
kwriteconfig6 --file kwinrc --group Plugins --key contrastEnabled false
kwriteconfig6 --file kwinrc --group Plugins --key wobblywindowsEnabled false
```

---

## Paso 5: virt-manager

**Pon la VM a 1920×1080** (o la resolución que uses en ventana) y en virt-manager:

- **Ver → Escalar pantalla → Siempre**.
- **Editar → Preferencias → Consola → Redimensionar el invitado con la ventana → Desactivado**.

¿Por qué? Si tu monitor es 4K y pones la VM a pantalla completa, virt-manager le pide que se ponga **a 4K**: cuatro veces más píxeles por fotograma, y con `egl-headless` cada uno se copia de la gráfica a la memoria y pasa por SPICE. Así, la VM dibuja a 1080p y virt-manager la amplía. Se ve un poco menos nítida, pero va igual de fluida que en ventana.

### Desactiva el VRR en el host (NVIDIA)

Con NVIDIA, **desactiva la frecuencia variable (VRR, *adaptive sync*)** en el escritorio del host mientras uses la VM. En KDE Plasma, en modo **Automático**, el VRR se activa cuando hay una ventana a pantalla completa, y con el driver de NVIDIA eso provoca tirones y fallos de imagen en la ventana de la VM. Con el VRR desactivado, la VM va fluida.

En KDE Plasma: **Preferencias del sistema → Pantalla y monitor → Sincronización adaptativa → Nunca**. O por terminal:

```sh
kscreen-doctor -o
kscreen-doctor output.NOMBRE_SALIDA.vrrpolicy.never
```

Con gráficas **AMD** o **Intel** en el host no debería hacer falta, aunque no lo he probado.

---

## Comprobar que funciona

En la VM, en una terminal del escritorio:

```sh
glxinfo -B | grep -E 'renderer|Accelerated'
sudo dmesg | grep features
```

- `renderer: virgl (…)` y `Accelerated: yes`.
- `[drm] features: +virgl`.

Y lo importante: **arrastra una ventana y haz scroll**. Sin letras rotas, sin restos y con el ratón pegado al tuyo.

---

## Errores y soluciones

| Síntoma | Causa | Solución |
|---|---|---|
| `llvmpipe` en la VM y `features: -virgl` | La gráfica virtual no tiene 3D | Paso 3: `accel3d='yes'`, sin `device='virtio-vga'`, caché de libvirt borrada |
| El log dice `virtio-vga` y no `virtio-vga-gl` | libvirt crea la gráfica sin 3D | Quita `device='virtio-vga'`, borra la caché de capacidades y reinicia libvirtd |
| `eglInitialize failed: EGL_NOT_INITIALIZED` | QEMU no ve los dispositivos de NVIDIA | Paso 2: `cgroup_device_acl` |
| La VM arranca pero el visor sale en **negro** con `gl enable='yes'` | NVIDIA + Wayland: el visor no muestra la imagen OpenGL directa | Usa `egl-headless` + SPICE normal (paso 3) |
| `virt-viewer`: solo puede unirse con `--attach` | La pantalla tiene `listen type='none'` | `virt-viewer --attach -c qemu:///system NOMBRE_VM` |
| Los cambios de `virsh edit` no hacen nada | La VM estaba encendida | Apagarla del todo y volver a arrancarla |
| `virsh edit`: no se encontró `vi` | sudo limpia el `EDITOR` | `sudo env EDITOR=nano virsh edit NOMBRE_VM` |
| Restos de ventanas al arrastrar | KWin redibuja solo una parte | `KWIN_USE_BUFFER_AGE=0` |
| Puntero en un cuadro negro | El cursor llega sin transparencia | Instala `spice-vdagent` |
| Ratón con retraso, ventanas que se enganchan | Falta el agente de SPICE (canal `disconnected`) | Instala y activa `spice-vdagent` |
| Muy lento con todo | `streaming mode='off'` o la VM a 4K | `streaming mode='all'` y la VM a 1080p con escalado |
| Mucho peor a pantalla completa | La VM se redimensiona a la resolución del monitor, o salta el VRR del host | Paso 5: escalado y VRR desactivado |
| `glxinfo: unable to open display` | Lo has lanzado por SSH | Lánzalo en una terminal del escritorio de la VM |
| Compilaste Mesa en la VM y sigue en llvmpipe | El problema era del host (`-virgl`) | Pasos 1 a 3 |

### Para saber si el fallo es de la VM o del visor

Si la VM no se ve, haz una captura sin pasar por virt-manager:

```sh
virsh -c qemu:///system screenshot NOMBRE_VM /tmp/vm.png
xdg-open /tmp/vm.png
```

Si en la captura se ve la VM, **la VM y el 3D funcionan**, y el fallo es del visor.

---

## Compartir archivos y portapapeles

### Copiar y pegar texto

Lo da el agente **spice-vdagent** del paso 4: copias en el host y pegas en la VM, y al revés. No hace falta nada más.

### Arrastrar archivos

Con el agente instalado, puedes **arrastrar un archivo** desde el gestor de archivos del host a la ventana de la VM, y aparece en la carpeta de **Descargas** del usuario de la VM. Funciona con **virt-viewer / remote-viewer**; virt-manager no lo admite. Para archivos sueltos es lo más rápido.

### Una carpeta compartida (virtiofs)

Para trabajar con los mismos archivos desde el host y la VM, lo mejor es **virtiofs**: una carpeta del host que la VM monta como si fuera un disco suyo, con el rendimiento de un sistema de archivos local.

**En el host:**

```sh
sudo emerge -av app-emulation/virtiofsd      # Gentoo
mkdir -p ~/compartida
```

(En otras distros: Arch `virtiofsd`, Debian/Ubuntu `virtiofsd`, Fedora `virtiofsd`.)

Con la VM apagada, en `virsh edit`, virtiofs necesita que la memoria de la VM se pueda compartir con el proceso de `virtiofsd`. Dentro de `<domain>`, al mismo nivel que `<memory>`:

```xml
<memoryBacking>
  <source type='memfd'/>
  <access mode='shared'/>
</memoryBacking>
```

Y dentro de `<devices>`:

```xml
<filesystem type='mount' accessmode='passthrough'>
  <driver type='virtiofs'/>
  <source dir='/home/TU_USUARIO/compartida'/>
  <target dir='compartida'/>
</filesystem>
```

- `source dir`: la carpeta del host.
- `target dir`: no es una ruta, es una **etiqueta** con la que la VM monta la carpeta.

En virt-manager es lo mismo con ratón: en **Memoria**, marca **Habilitar memoria compartida**, y en **Añadir hardware → Sistema de archivos**, elige el controlador **virtiofs**.

**En la VM:**

```sh
sudo mkdir -p /mnt/compartida
sudo mount -t virtiofs compartida /mnt/compartida
```

Para montarla en cada arranque, una línea en `/etc/fstab` de la VM:

```
compartida  /mnt/compartida  virtiofs  defaults,nofail  0 0
```

Con `nofail`, si un día la quitas de la configuración de la VM, la VM arranca igual.

Cosas a tener en cuenta:

- Los **permisos** pasan tal cual: un archivo del usuario 1000 en el host es del usuario 1000 en la VM. Si los dos usuarios tienen el mismo número (lo normal si es el primero en ambos), todo encaja.
- **La VM puede escribir en esa carpeta del host.** Comparte una carpeta dedicada, nunca tu carpeta personal entera: si la VM se viera comprometida, solo tendría acceso a esa carpeta.
- El kernel de la VM necesita `CONFIG_VIRTIO_FS`. El de distribución de Gentoo y el de casi todas las distros ya lo traen.
- Las copias del disco de la VM no incluyen lo que hay en la carpeta compartida: está en el host.

Más información: [Wiki de Gentoo: Virtiofs](https://wiki.gentoo.org/wiki/Virtiofs) y [libvirt: Sharing files with Virtiofs](https://libvirt.org/kbase/virtiofs.html).

---

## Otras opciones

- **Gráfica integrada:** si tu procesador tiene gráfica integrada (AMD o Intel), puedes usarla como `rendernode` solo para las VMs, con el camino directo (`gl enable='yes'`), y dejar la NVIDIA para tu escritorio. Con Mesa, el camino directo funciona muy bien.
- **Paso de la gráfica entera (GPU passthrough):** le das a la VM una gráfica física completa, con VFIO. Es el máximo rendimiento, pero necesitas **dos gráficas**, porque la que pasas deja de estar disponible para el host.
- **Vulkan en la VM (Venus):** virglrenderer tiene un modo para Vulkan, más reciente y más delicado de configurar. Para un escritorio no hace falta.

---

*Parte de la serie [Gentoo blindado](guia-gentoo-blindado.md). Si algo de esto no te funciona con tu combinación de gráfica, driver y escritorio, abre un issue con la salida de los comandos del diagnóstico.*
