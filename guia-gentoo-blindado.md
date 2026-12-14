# Gentoo blindado en una máquina virtual

Guía que acompaña a la serie de vídeos de YouTube. Montamos en una máquina virtual un Gentoo con:

- **Secure Boot con claves propias**: solo arranca lo que firmas tú, sin claves de Microsoft ni del fabricante.
- **Kernel UKI firmado**: el kernel, el initramfs y la línea de arranque en un solo archivo firmado.
- **Disco cifrado con LUKS2** que se abre solo con el **TPM** (únicamente si el arranque es el tuyo), con una **llave FIDO2** o con una **clave de recuperación**.
- **btrfs con subvolúmenes**, compresión zstd e instantáneas antes de cada actualización.
- **systemd**, **KDE Plasma** con aceleración 3D, cortafuegos con **nftables** y **SSH solo con llave**.

Cada paso tiene los **comandos listos para copiar y pegar**, con una explicación corta de qué hace cada uno. La idea es hacerlo primero en una VM, donde equivocarse no cuesta nada, y luego aplicarlo a un PC real.

Después de instalar, sigue con [**despues-de-instalar.md**](despues-de-instalar.md): qué protege este montaje y qué no, el plan de emergencia, el mantenimiento y un glosario.

> **Aviso:** los vídeos son largos y Gentoo compila. No te quedes mirando la pantalla mientras compila: déjalo trabajando y vuelve luego. Paciencia.

El `make.conf` genérico está en este mismo repositorio: [`make.conf`](make.conf). Y si tienes una NVIDIA y quieres 3D en tus VMs: [vm-nvidia-aceleracion-3d.md](vm-nvidia-aceleracion-3d.md).

---

## Índice

1. [Antes de empezar](#antes-de-empezar)
2. [Ep. 1: La máquina virtual](#ep-1-la-máquina-virtual)
3. [Ep. 2: La ISO y sus firmas](#ep-2-la-iso-y-sus-firmas)
4. [Ep. 3: El live](#ep-3-el-live)
5. [Ep. 4: Particiones](#ep-4-particiones)
6. [Ep. 5: LUKS2](#ep-5-luks2)
7. [Ep. 6: btrfs](#ep-6-btrfs)
8. [Ep. 7: El stage3](#ep-7-el-stage3)
9. [Ep. 8: Chroot y Portage](#ep-8-chroot-y-portage)
10. [Ep. 9: Lo básico](#ep-9-lo-básico)
11. [Ep. 10: El kernel en un solo archivo](#ep-10-el-kernel-en-un-solo-archivo)
12. [Ep. 11: Gestor de arranque y primer arranque](#ep-11-gestor-de-arranque-y-primer-arranque)
13. [Ep. 12: Secure Boot con tus claves](#ep-12-secure-boot-con-tus-claves)
14. [Ep. 13: TPM y llave FIDO2](#ep-13-tpm-y-llave-fido2)
15. [Ep. 14: Escritorio y remate](#ep-14-escritorio-y-remate)
16. [Problemas frecuentes](#problemas-frecuentes)
17. [Enlaces](#enlaces)

---

## Antes de empezar

### Qué necesitas

| Cosa | Por qué |
|---|---|
| Un PC con Linux y virtualización por hardware (SVM en AMD, VT-x en Intel) | Para que la VM vaya casi a velocidad nativa |
| 16 GB de RAM o más (yo le doy 32 GB a la VM) | Compilar gasta mucha memoria |
| Unos 150 GB libres | El disco de la VM crece según se usa |
| Una llave FIDO2 (YubiKey, Token2, Nitrokey…) | Opcional, para el ep. 13. Sin ella, contraseña |
| Paciencia | Gentoo compila |

### Cómo saber dónde estás

Durante la serie vas a tener varias terminales abiertas. Antes de pegar un comando, mira dónde estás:

| Prompt | Dónde |
|---|---|
| El de siempre de tu PC | Tu PC (el host) |
| `livecd ~ #` | El live de la ISO, como root |
| `(chroot) livecd / #` | Dentro del sistema nuevo, en el chroot |
| `tuusuario@gentoo-blindado ~ %` | La VM ya instalada |

Si dudas, `cat /etc/hostname`. Ojo: el `(chroot)` del prompt se queda pegado al salir del chroot. Manda el hostname, no el prompt.

### Cómo usar esta guía

- **Pega los bloques de uno en uno** y mira que el anterior ha terminado bien antes de pegar el siguiente. Si un comando de un bloque falla, los que vienen detrás se ejecutan igual.
- Los bloques marcados con ⚠️ **se pegan línea a línea**: llevan un `exit`, un comando que borra algo o uno que pide confirmación.
- Antes de pegar, **comprueba dónde estás** con la tabla de arriba.
- Cambia lo que va en MAYÚSCULAS (`IP_DE_LA_VM`, `TU_USUARIO`, `NOMBRE_VM`) por lo tuyo.
- Si quieres entender una opción, mira su `man`. Truco: dentro del man, `/^ *--opcion` salta a donde se explica.
- **En zsh, los paquetes con `=` van entre comillas**: `emerge --config '=sys-kernel/gentoo-kernel-7.3.8'`.
- **Nunca guardes en un archivo ni grabes en vídeo** una clave de recuperación o una contraseña.

### La cadena de arranque

Todo lo que montamos en la serie sirve para proteger esta cadena. Cada eslabón comprueba el siguiente:

```
 Firmware UEFI ── comprueba la firma (Secure Boot, tus claves) ──┐
                                                                  ▼
                                                           systemd-boot
                                                                  │ comprueba la firma
                                                                  ▼
                                   UKI = kernel + initramfs + línea de arranque (firmado)
                                                                  │ el TPM mide el UKI (PCR 11)
                                                                  ▼
                       initramfs: pide la clave del disco al TPM, a la llave FIDO2
                                  o a la clave de recuperación
                                                                  │
                                                                  ▼
                                   LUKS2 abierto ──► btrfs (@, @home…) ──► tu sistema
```

Si alguien cambia cualquier pieza (el cargador, el kernel, el initramfs o la línea de arranque), la firma deja de cuadrar y no arranca. Y si arrancara algo que no es tuyo, el TPM no soltaría la clave del disco.

---

## Ep. 1: La máquina virtual

**Al acabar:** una VM con UEFI, Secure Boot sin ninguna clave (modo setup) y TPM 2.0.

**Las piezas:** KVM es el motor (parte del kernel, deja a la VM usar tu CPU real). QEMU se inventa el resto del hardware: disco, red, pantalla, TPM. libvirt lo gestiona todo, y virt-manager es la ventana desde la que lo ves. Comparación: KVM es el motor, QEMU la carrocería, libvirt el taller y virt-manager el mostrador.

### 1. Comprobar la virtualización

```sh
grep -cE 'svm|vmx' /proc/cpuinfo
ls -l /dev/kvm
sudo dmesg | grep -i kvm
```

- El `grep` cuenta los hilos con virtualización por hardware. Si da 0, actívala en la BIOS (SVM en AMD, VT-x en Intel).
- Lo que confirma que funciona es que **exista `/dev/kvm`**.
- En `dmesg`, busca `Nested Paging enabled` (AMD) o `EPT` (Intel): es la traducción de memoria por hardware, lo que más se nota en el rendimiento.

### 2. Instalar los paquetes

| Distro | Comando |
|---|---|
| Gentoo | `sudo emerge -av app-emulation/qemu app-emulation/libvirt app-emulation/virt-manager sys-firmware/edk2-bin app-crypt/swtpm` |
| Arch | `sudo pacman -S qemu-full libvirt virt-install virt-manager edk2-ovmf swtpm dnsmasq` |
| Debian / Ubuntu | `sudo apt install qemu-system-x86 libvirt-daemon-system virtinst virt-manager ovmf swtpm swtpm-tools` |
| Fedora | `sudo dnf install @virtualization swtpm swtpm-tools` |

- **QEMU**: el emulador. **libvirt**: el servicio que gestiona las VMs, sus discos y la red. **virt-manager / virt-install**: para crearlas y verlas. **OVMF / edk2**: el firmware UEFI con Secure Boot. **swtpm**: el TPM emulado.
- En Gentoo, revisa las USE de QEMU: `QEMU_SOFTMMU_TARGETS="x86_64"` y las USE `opengl`, `virgl`, `spice` y `usbredir` (las tres primeras para el 3D del ep. 14, la última para pasar la llave del ep. 13). En libvirt, `qemu` y `virt-network`. En virt-manager, `gui`.

### 3. Servicio y grupo

```sh
sudo systemctl enable --now libvirtd
sudo usermod -aG libvirt $USER
```

- `enable --now` lo activa en cada arranque y lo arranca ya.
- `-aG`: **la `a` es importante**. Sin ella, tu usuario sale de todos sus otros grupos (y puedes perder sudo).
- El grupo vale a partir de la siguiente sesión. Ojo: estar en el grupo `libvirt` es casi como ser root.

### 4. Comprobar el host

```sh
sudo virt-host-validate qemu
sudo virsh net-list --all
```

- Las líneas de virtualización por hardware y de `/dev/kvm` tienen que salir **PASS**. El aviso de SEV/TDX (cifrado de memoria de VMs) es normal en procesadores de escritorio.
- La red `default` tiene que estar activa y con inicio automático. Si no: `sudo virsh net-start default` y `sudo virsh net-autostart default`.
- **Si tienes cortafuegos propio** con la entrada en `drop`, deja pasar la interfaz `virbr0`. Si no, la VM no tendrá IP.

### 5. El disco virtual

```sh
sudo qemu-img create -f qcow2 -o nocow=on /var/lib/libvirt/images/gentoo-blindado.qcow2 120G
sudo qemu-img info /var/lib/libvirt/images/gentoo-blindado.qcow2
lsattr /var/lib/libvirt/images/gentoo-blindado.qcow2
```

- **qcow2** crece según se usa: `virtual size` es lo que ve la VM (120 GiB) y `disk size`, lo que ocupa de verdad.
- **`-o nocow=on`**, si tu host usa **btrfs**: un qcow2 (copy-on-write) encima de btrfs (copy-on-write), con otro btrfs dentro, se fragmenta muchísimo. Con `nocow`, `lsattr` enseña una `C`. Si tu host no es btrfs, quita esa opción.

### 6. Crear la VM

```sh
sudo virt-install \
  --name gentoo-blindado \
  --memory 16384 --vcpus 8 \
  --cpu host-passthrough \
  --machine q35 \
  --boot uefi,firmware.feature0.name=secure-boot,firmware.feature0.enabled=yes,firmware.feature1.name=enrolled-keys,firmware.feature1.enabled=no \
  --tpm model=tpm-crb,backend.type=emulator,backend.version=2.0 \
  --disk path=/var/lib/libvirt/images/gentoo-blindado.qcow2,bus=virtio,driver.discard=unmap,boot.order=2 \
  --disk device=cdrom,bus=sata,boot.order=1 \
  --network network=default,model=virtio \
  --video virtio \
  --osinfo linux2022 \
  --install no_install=yes \
  --noautoconsole
```

| Opción | Qué hace |
|---|---|
| `--memory`, `--vcpus` | RAM en MiB e hilos. Ajústalo a tu PC (yo uso 32768 y 16) |
| `--cpu host-passthrough` | La VM ve tu CPU tal cual. Permite compilar con `-march=native` |
| `--machine q35` | Chipset moderno, necesario para UEFI con Secure Boot |
| `--boot uefi,…` | UEFI con Secure Boot, **sin claves** (`enrolled-keys` desactivado): modo setup |
| `--tpm …version=2.0` | TPM 2.0 emulado con swtpm |
| Primer `--disk` | El disco, en virtio. `discard=unmap` devuelve al host el espacio que la VM libera |
| Segundo `--disk` | Lector de CD vacío, el primero en arrancar |
| `--network`, `--video` | Virtio: lo más rápido en una VM |
| `--install no_install=yes` | Crea la VM sin instalar nada |

La VM arrancará y no encontrará nada. Apágala:

```sh
sudo virsh destroy gentoo-blindado
```

`destroy` no borra nada: es quitar el enchufe. Más adelante, apaga siempre con `virsh shutdown` o desde dentro.

### Comprobar

```sh
sudo virsh dumpxml gentoo-blindado | grep -E 'loader|nvram|tpm|secure'
```

Tiene que salir el firmware `…secboot…` con `secure='yes'`, una NVRAM creada desde la plantilla **sin claves** y el `tpm`.

### Consejo: editar la VM

```sh
sudo env EDITOR=nano virsh edit gentoo-blindado
```

`sudo` limpia tus variables de entorno, así que `virsh edit` no ve tu editor y busca `vi`. Con `env` se lo pasas. Los cambios solo se aplican tras **apagar la VM del todo** y volver a arrancarla.

---

## Ep. 2: La ISO y sus firmas

**Al acabar:** la ISO mínima descargada, verificada y metida en la VM.

**Por qué:** todo sale de este archivo. El **hash** solo dice que ha llegado entero; quien cambie la ISO puede cambiar el hash de al lado. La **firma GPG** no la puede falsificar nadie sin la clave privada de Gentoo.

En tu PC:

```sh
mkdir -p ~/isos/gentoo && cd ~/isos/gentoo
BASE=https://distfiles.gentoo.org/releases/amd64/autobuilds
ISO=$(curl -s $BASE/latest-install-amd64-minimal.txt | grep -o '[0-9TZ]*/install-amd64-minimal-[0-9TZ]*\.iso' | head -n1)
echo $ISO
curl -LO $BASE/$ISO
curl -LO $BASE/$ISO.asc
curl -LO $BASE/$ISO.sha256
```

- `latest-…txt` dice cuál es la ISO más reciente (y va firmado). `$( … )` guarda la salida en la variable.
- `curl -L` sigue redirecciones y `-O` guarda con el nombre original.

La clave de Gentoo, directamente de su dominio (WKD):

```sh
gpg --auto-key-locate=clear,nodefault,wkd --locate-key releng@gentoo.org
gpg --fingerprint releng@gentoo.org
```

Compara la huella de la **Automated Weekly Release Key** con la de [gentoo.org/downloads/signatures](https://www.gentoo.org/downloads/signatures/): `13EB BDBE DE7A 1277 5DFD B1BA BB57 2E0E 2D18 2910`.

Verifica:

```sh
gpg --verify install-amd64-minimal-*.iso.asc install-amd64-minimal-*.iso
sha256sum install-amd64-minimal-*.iso
cat install-amd64-minimal-*.iso.sha256
```

- Tiene que decir **Firma correcta** (*Good signature*). El aviso de que la clave "no está certificada" es normal: solo dice que tú no la has firmado.
- Las dos sumas SHA256 tienen que ser idénticas.

Prueba lo que pasa si alguien toca la ISO:

```sh
cp install-amd64-minimal-*.iso /tmp/falsa.iso
echo "hola" >> /tmp/falsa.iso
gpg --verify install-amd64-minimal-*.iso.asc /tmp/falsa.iso
rm /tmp/falsa.iso
```

Cinco bytes añadidos y la firma pasa a **INCORRECTA**.

Mete la ISO en la VM:

```sh
sudo cp install-amd64-minimal-*.iso /var/lib/libvirt/images/gentoo-minimal.iso
sudo virsh change-media gentoo-blindado sda /var/lib/libvirt/images/gentoo-minimal.iso --insert --config
sudo virsh domblklist gentoo-blindado
```

- La copiamos a `/var/lib/libvirt/images` porque QEMU no se ejecuta con tu usuario y no puede leer tu carpeta personal.
- Aunque haya Secure Boot, la ISO arranca: en modo setup todavía no se comprueban firmas.

---

## Ep. 3: El live

**Al acabar:** el live arrancado, comprobada la VM y conectado por SSH desde tu PC.

En la consola de la VM (virt-manager):

```sh
loadkeys es
ip -br a
passwd
rc-service sshd start
```

- `loadkeys es`: teclado español (Latinoamérica: `la-latin1`). Solo dura lo que dure el live.
- `ip -br a`: apunta la IP de la tarjeta virtio, del rango `192.168.122.x`.
- `passwd`: la ISO pone a root una contraseña aleatoria; pon una para poder entrar por SSH. Solo existe en el live.
- El live usa **OpenRC** (`rc-service`); el sistema que instalaremos usará systemd.

Desde tu PC:

```sh
ssh root@IP_DE_LA_VM
```

Para comprobar la huella antes de decir `yes`, en la consola de la VM: `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`.

Comprueba la VM:

```sh
ls /sys/firmware/efi
od -An -t u1 /sys/firmware/efi/efivars/SetupMode-8be4df61-93ca-11d2-aa0d-00e098032b8c
od -An -t u1 /sys/firmware/efi/efivars/SecureBoot-8be4df61-93ca-11d2-aa0d-00e098032b8c
ls /dev/tpm*
lsblk
```

| Comprobación | Resultado esperado |
|---|---|
| `/sys/firmware/efi` | Existe: arrancado en UEFI |
| SetupMode | Último número **1**: modo setup, sin claves |
| SecureBoot | Último número **0**: aún no exige firmas |
| `/dev/tpm*` | `tpm0` y `tpmrm0`: hay TPM 2.0 |
| `lsblk` | Un disco `vda` vacío |

En las variables EFI, los cuatro primeros números son atributos; el último es el valor.

---

## Ep. 4: Particiones

**Al acabar:** tabla GPT con la partición EFI y una partición grande para cifrar.

| Partición | Tamaño | Tipo | Contenido | Se monta en |
|---|---|---|---|---|
| `/dev/vda1` | 1 GiB | EFI System | FAT32 | `/efi` |
| `/dev/vda2` | El resto | Linux LUKS | LUKS2 → btrfs | `/` y subvolúmenes |

- La **ESP** es lo único que lee el firmware. No se puede cifrar, por eso todo lo que va dentro irá **firmado**. 1 GiB porque cada UKI ocupa unos 50 MB.
- Sin swap: si un día la quieres, zram o archivo.

⚠️ **Línea a línea**: comprueba con el primero que `vda` es el disco correcto antes de borrarlo.

```sh
lsblk -o NAME,SIZE,TYPE
wipefs -a /dev/vda
```

`wipefs -a` borra cualquier firma anterior del disco. **No pregunta nada**: en un PC real, comprueba tres veces que es el disco correcto.

```sh
sfdisk /dev/vda <<'EOF'
label: gpt
size=1GiB, type=U, name=EFI
type=CA7D7CCB-63ED-4C53-861C-1742536059CC, name=gentoo_luks
EOF
mkfs.vfat -F 32 -n EFI /dev/vda1
```

- Todo lo que va entre `<<'EOF'` y `EOF` se le pasa a sfdisk.
- `type=U` es el atajo de "EFI System". El código largo es el tipo **Linux LUKS** de la especificación de systemd.
- La partición sin `size` ocupa el resto del disco.
- `mkfs.vfat -F 32`: la ESP siempre en FAT32. Ojo al `1` de `vda1`.

```sh
lsblk -o NAME,SIZE,PARTTYPENAME,PARTLABEL,FSTYPE /dev/vda
```

Si el tipo de `vda2` sale en blanco o como `unknown`, no pasa nada: tu versión de las herramientas no tiene nombre para ese código.

---

## Ep. 5: LUKS2

**Al acabar:** la partición grande cifrada y abierta.

**Cómo funciona:** los datos se cifran con una **clave maestra** aleatoria que nunca ves. Cada **ranura** (*keyslot*, hay 32 en LUKS2) guarda una copia de esa clave protegida con algo distinto: una contraseña, una llave FIDO2, el TPM. Cualquiera de ellas abre el disco, y añadir o quitar una no obliga a recifrar nada.

```sh
cryptsetup benchmark
```

Busca `aes-xts` con clave de 512 bits: es lo que usa LUKS2 por defecto y tu CPU lo acelera por hardware. La línea de `argon2id` muestra cuánta memoria gasta cada intento de contraseña (1 GiB): eso hace inútiles los ataques por fuerza bruta.

```sh
cryptsetup luksFormat --type luks2 --label gentoo_luks /dev/vda2
```

Escribe **YES** en mayúsculas y una contraseña **provisional**. En el ep. 13 añadiremos la llave y el TPM, y la podrás quitar. Apúntala bien hasta entonces.

```sh
cryptsetup luksDump /dev/vda2
cryptsetup open /dev/vda2 gentoo_crypt
cryptsetup refresh --allow-discards --persistent gentoo_crypt
```

- `luksDump`: versión, cifrado y ranuras. Nunca la clave.
- `open`: crea `/dev/mapper/gentoo_crypt`. Lo que escribas ahí se cifra al vuelo en `vda2`.
- `refresh --allow-discards --persistent`: deja pasar el **TRIM** y lo guarda en la cabecera, para que se aplique siempre. Inconveniente: alguien con el disco podría ver qué zonas están ocupadas, no su contenido.

### Copia de la cabecera

```sh
cryptsetup luksHeaderBackup /dev/vda2 --header-backup-file /root/luks-cabecera.img
```

Y desde tu PC (antes de reiniciar el live, porque su `/root` está en RAM):

```sh
scp root@IP_DE_LA_VM:/root/luks-cabecera.img ~/luks-cabecera.img
```

- Si la cabecera se estropea, no hay forma de recuperar los datos. Guarda la copia en un sitio **cifrado**.
- La copia **abre el disco** con las ranuras que tenía al hacerla. Si luego quitas la contraseña, la copia vieja la seguiría aceptando: renuévala en el ep. 13.

---

## Ep. 6: btrfs

**Al acabar:** btrfs dentro del cifrado, con subvolúmenes, montado en `/mnt/gentoo`.

**Por qué btrfs:** es *copy-on-write* (nunca escribe encima de un dato), así que las instantáneas son inmediatas. Tiene checksums de todo y compresión transparente.

| Subvolumen | Se monta en | Por qué aparte |
|---|---|---|
| `@` | `/` | El sistema: lo que se fotografía antes de cada actualización |
| `@home` | `/home` | Tus archivos no retroceden si restauras el sistema |
| `@snapshots` | `/.snapshots` | Las instantáneas, fuera de lo que se fotografía |
| `@var_log` | `/var/log` | Los logs sobreviven a una restauración y cuentan qué falló |
| `@var_cache` | `/var/cache` | Código fuente y binarios: ocupan mucho y se pueden volver a bajar |

```sh
mkfs.btrfs -L gentoo /dev/mapper/gentoo_crypt
```

Siempre **dentro** del volumen descifrado, nunca en `vda2`. Los metadatos van por duplicado (`DUP`) aunque haya un solo disco.

```sh
mount /dev/mapper/gentoo_crypt /mnt/gentoo
for s in @ @home @snapshots @var_log @var_cache; do
  btrfs subvolume create /mnt/gentoo/$s
done
btrfs subvolume list /mnt/gentoo
umount /mnt/gentoo
```

```sh
cat /sys/block/vda/queue/rotational
OPTS=noatime,compress=zstd:3,ssd
mount -o $OPTS,subvol=@ /dev/mapper/gentoo_crypt /mnt/gentoo
mkdir -p /mnt/gentoo/{efi,home,.snapshots,var/log,var/cache}
mount -o $OPTS,subvol=@home      /dev/mapper/gentoo_crypt /mnt/gentoo/home
mount -o $OPTS,subvol=@snapshots /dev/mapper/gentoo_crypt /mnt/gentoo/.snapshots
mount -o $OPTS,subvol=@var_log   /dev/mapper/gentoo_crypt /mnt/gentoo/var/log
mount -o $OPTS,subvol=@var_cache /dev/mapper/gentoo_crypt /mnt/gentoo/var/cache
mount -o umask=0077 /dev/vda1 /mnt/gentoo/efi
```

- `rotational` da **1** en la VM: el disco virtual dice ser mecánico. Por eso forzamos `ssd`.
- `noatime`: no escribe la hora de acceso en cada lectura. `compress=zstd:3`: compresión equilibrada.
- `discard=async` no hace falta: el kernel lo activa solo.
- Primero `@`, y dentro, las carpetas para los demás.
- La ESP con `umask=0077`: solo root puede leerla. Va en `/efi`, no en `/boot`.

```sh
findmnt -R /mnt/gentoo -o TARGET,SOURCE,OPTIONS
```

---

## Ep. 7: El stage3

**Al acabar:** un Gentoo base descomprimido y verificado.

```sh
chronyd -q
cd /mnt/gentoo
BASE=https://distfiles.gentoo.org/releases/amd64/autobuilds
STAGE=$(curl -s $BASE/latest-stage3-amd64-desktop-systemd.txt | grep -o '[0-9TZ]*/stage3-amd64-desktop-systemd-[0-9TZ]*\.tar\.xz' | head -n1)
curl -LO $BASE/$STAGE
curl -LO $BASE/$STAGE.asc
gpg --import /usr/share/openpgp-keys/gentoo-release.asc
gpg --verify stage3-amd64-desktop-systemd-*.tar.xz.asc stage3-amd64-desktop-systemd-*.tar.xz
```

- `chronyd -q`: pone la hora en punto. Con la hora mal, fallan HTTPS y las firmas.
- El **stage3** es un Gentoo mínimo ya compilado: herramientas, compilador y Portage. Elegimos **desktop-systemd**.
- La clave viene **dentro de la ISO** que ya verificaste: cadena de confianza.

```sh
tar xpvf stage3-amd64-desktop-systemd-*.tar.xz --xattrs-include='*.*' --numeric-owner
rm stage3-amd64-desktop-systemd-*.tar.xz*
```

| Opción | Qué hace |
|---|---|
| `x p v f` | Extraer, conservar permisos, mostrar lo que saca, desde este archivo |
| `--xattrs-include='*.*'` | Conserva los atributos extendidos (por ejemplo, las *capabilities* de `ping`) |
| `--numeric-owner` | Usa los números de usuario del archivo, no los nombres del live |

Descomprime **en la carpeta actual**: por eso el `cd /mnt/gentoo`.

---

## Ep. 8: Chroot y Portage

**Al acabar:** dentro del sistema nuevo, con perfil, `make.conf` y todo actualizado.

### Entrar en el chroot

```sh
cp --dereference /etc/resolv.conf /mnt/gentoo/etc/
mount --types proc /proc /mnt/gentoo/proc
mount --rbind /sys /mnt/gentoo/sys
mount --make-rslave /mnt/gentoo/sys
mount --rbind /dev /mnt/gentoo/dev
mount --make-rslave /mnt/gentoo/dev
mount --bind /run /mnt/gentoo/run
mount --make-slave /mnt/gentoo/run
chroot /mnt/gentoo /bin/bash
source /etc/profile
export PS1="(chroot) ${PS1}"
```

- Copiamos el DNS y prestamos al sistema nuevo `/proc`, `/sys` (con las variables EFI), `/dev` (con el disco y el TPM) y `/run`.
- `rbind` monta también lo que hay dentro. `make-rslave`: los cambios van en un solo sentido, para no desmontar sin querer cosas del live al salir.
- `chroot`: a partir de aquí, `/mnt/gentoo` es `/`.

### Portage y el perfil

```sh
emerge-webrsync
eselect profile list | grep -E 'plasma|desktop'
eselect profile set default/linux/amd64/23.0/desktop/plasma/systemd
```

- `emerge-webrsync`: descarga el árbol de Portage (las recetas de todos los paquetes) por HTTPS y **comprueba su firma**.
- El **perfil** pone los valores por defecto. `plasma/systemd` activa, entre otras, las USE de KDE y Qt.

### El make.conf

Descarga el [`make.conf`](make.conf) de este repositorio y cópialo en `/etc/portage/make.conf`. Las partes marcadas con **CAMBIAR** son las que tienes que adaptar:

- **`-march=native`**: compila para tu procesador (funciona gracias a `host-passthrough`).
- **`MAKEOPTS`**: tantos hilos como le hayas dado a la VM, contando unos 2 GB de RAM por hilo.
- **Servidores de descarga**: los de tu país, con `mirrorselect`.

Qué significa cada línea, para los que empiezan:

| Variable | Para qué |
|---|---|
| `COMMON_FLAGS` | Opciones del compilador. `-O2` es el equilibrio seguro; `-march` el procesador; `-pipe` usa memoria en vez de archivos temporales |
| `CFLAGS`, `CXXFLAGS`, `FCFLAGS`, `FFLAGS` | Lo mismo para C, C++ y Fortran |
| `RUSTFLAGS` | Lo mismo para Rust |
| `MAKEOPTS` | Cuántos trabajos de compilación a la vez (`-j`) y freno por carga (`-l`) |
| `EMERGE_DEFAULT_OPTS` | Opciones que emerge usa siempre |
| `PORTAGE_NICENESS` y compañía | Compilar con prioridad baja, sin que el escritorio se resienta |
| `ACCEPT_KEYWORDS="~amd64"` | Rama de pruebas: versiones más nuevas. "Pruebas" no significa roto, pero si quieres cero sorpresas, quítalo |
| `ACCEPT_LICENSE` | Solo licencias libres, más firmware redistribuible |
| `VIDEO_CARDS="virgl"` | La gráfica virtual de QEMU |
| `L10N` | Idiomas de los programas |
| `LC_MESSAGES=C.utf8` | Mensajes de compilación en inglés: así los errores se buscan mejor |
| `USE` | Las opciones globales |

### Las USE

Las **USE** son lo que hace especial a Gentoo: eliges qué partes opcionales lleva cada programa. Se activan con el nombre y se desactivan con `-` delante.

- **Globales**, en `make.conf`: afectan a todo. Ponlas solo para lo que define el sistema: systemd, cifrado, Wayland, PipeWire…
- **Por paquete**, en `/etc/portage/package.use/`: lo recomendable para todo lo demás. Un archivo por paquete, con su nombre, y sabrás siempre por qué tiene algo.
- `emerge -pv paquete` enseña sus USE: en rojo las activas, en azul con `-` las desactivadas.

Las tres de este proyecto: **`dist-kernel`** (recompila los módulos externos al actualizar el kernel), **`modules-sign`** (firma los módulos) y **`secureboot`** (firma lo que arranca).

### Las instrucciones de tu CPU

```sh
emerge --oneshot app-portage/cpuid2cpuflags
echo "*/* $(cpuid2cpuflags)" > /etc/portage/package.use/00cpu-flags
```

Si `cpuid2cpuflags` falla, borra el archivo antes de repetir: se queda con solo `*/*`. Los avisos de `setlocale` desaparecen en el ep. 9.

### Actualizar

```sh
emerge --update --deep --newuse @world
```

- `--update`: lo más nuevo. `--deep`: también las dependencias de las dependencias. `--newuse`: recompila lo que tenga USE distintas.
- Puede tardar **horas**. Déjalo trabajando. Y lee las noticias de Gentoo: `eselect news read`.

### Opcional: paquetes binarios

Si no quieres compilarlo todo, Gentoo tiene un **binhost oficial** (ya configurado en el stage3). Sus binarios están compilados para un x86-64 genérico, así que para aprovecharlo pon `-march=x86-64-v3` en vez de `native`, ejecuta `getuto` y añade `getbinpkg binpkg-request-signature` a `FEATURES`.

Si tienes **otro Gentoo** que hace de binhost (yo uso mi PC), dos cosas importantes que aprendí:

- La VM llega al host siempre por **`192.168.122.1`**, que no cambia aunque el router cambie la IP de tu PC.
- **Nunca uses binarios del kernel ni de systemd** de otra máquina: van firmados con las claves de **esa** máquina. Exclúyelos:
  ```sh
  --usepkg-exclude sys-kernel/gentoo-kernel --usepkg-exclude sys-apps/systemd
  ```
  en `EMERGE_DEFAULT_OPTS`. Si no, con Secure Boot activado, la VM no arrancará.

### Dentro de /etc/portage

| Ruta | Para qué |
|---|---|
| `make.conf` | Configuración general |
| `package.use/` | USE por paquete |
| `package.accept_keywords/` | Mezclar ramas: un paquete de pruebas en un sistema estable |
| `package.mask/` | Prohibir una versión que da problemas |
| `package.unmask/` | Permitir algo que Gentoo ha enmascarado |
| `package.license/` | Aceptar licencias no libres una a una |
| `package.env/` y `env/` | Ajustes distintos por paquete |
| `patches/` | Tus propios parches, que se aplican solos al compilar |
| `repos.conf/` | Repositorios extra (GURU, overlays) |
| `binrepos.conf/` | Servidores de paquetes binarios |
| `bashrc` | Ganchos que se ejecutan en cada fase de cada paquete |

Un **overlay** es un repositorio de recetas propio, encima del oficial. Si algo no está en Gentoo, lo empaquetas tú y se actualiza con emerge como lo demás.

---

## Ep. 9: Lo básico

**Al acabar:** hora, idioma, teclado, fstab, compilación en RAM, zsh y tu usuario con sudo.

### Zona horaria e idioma

```sh
ln -sf ../usr/share/zoneinfo/Europe/Madrid /etc/localtime
nano /etc/locale.gen
```

Descomenta `es_ES.UTF-8 UTF-8` y `en_US.UTF-8 UTF-8` (Latinoamérica: `es_MX`, `es_AR`, `es_CO`…).

```sh
locale-gen
eselect locale set es_ES.UTF-8
env-update && source /etc/profile && export PS1="(chroot) ${PS1}"
cat /etc/locale.conf
```

- Con systemd, la zona horaria es un enlace. `timedatectl` no funciona en el chroot.
- `locale.conf` tiene que decir `LANG="es_ES.UTF-8"`.

### Teclado, nombre e identificador

```sh
echo "KEYMAP=es" > /etc/vconsole.conf
echo "gentoo-blindado" > /etc/hostname
systemd-machine-id-setup
```

`vconsole.conf` también va dentro del initramfs: así el PIN de la llave o la contraseña del LUKS se escriben con el teclado correcto al arrancar. Latinoamérica: `KEYMAP=la-latin1`.

### fstab

```sh
BTRFS=$(blkid -s UUID -o value /dev/mapper/gentoo_crypt)
ESP=$(blkid -s UUID -o value /dev/vda1)
O=noatime,compress=zstd:3,ssd
cat > /etc/fstab <<EOF
UUID=$BTRFS  /            btrfs  $O,subvol=@           0 0
UUID=$BTRFS  /home        btrfs  $O,subvol=@home       0 0
UUID=$BTRFS  /.snapshots  btrfs  $O,subvol=@snapshots  0 0
UUID=$BTRFS  /var/log     btrfs  $O,subvol=@var_log    0 0
UUID=$BTRFS  /var/cache   btrfs  $O,subvol=@var_cache  0 0
UUID=$ESP    /efi         vfat   umask=0077            0 2
tmpfs        /var/tmp/portage  tmpfs  size=20G,uid=portage,gid=portage,mode=775,nosuid,nodev,noatime  0 0
EOF
findmnt --verify --tab-file /etc/fstab
```

- **UUID** en vez de `vda1`: los nombres de disco pueden cambiar; el UUID no. Ojo: es el UUID del btrfs **de dentro** del cifrado.
- `EOF` **sin comillas**: así la shell sustituye las variables.
- La última línea es la **compilación en RAM**: Portage compila en `/var/tmp/portage`, y en memoria va más rápido y no gasta el SSD. `size=20G` es un máximo, no lo reserva. **Con 16 GB de RAM o menos, ponlo más pequeño o quita la línea.**
- `findmnt --verify` revisa el fstab antes de que lo descubras al arrancar.

```sh
mkdir -p /var/tmp/portage
mount /var/tmp/portage
```

### Los paquetes grandes, al disco

```sh
mkdir -p /var/tmp/notmpfs /etc/portage/env /etc/portage/package.env
chown portage:portage /var/tmp/notmpfs
echo 'PORTAGE_TMPDIR="/var/tmp/notmpfs"' > /etc/portage/env/notmpfs.conf
cat > /etc/portage/package.env/notmpfs <<'EOF'
www-client/firefox notmpfs.conf
dev-qt/qtwebengine notmpfs.conf
llvm-core/llvm notmpfs.conf
llvm-core/clang notmpfs.conf
dev-lang/rust notmpfs.conf
sys-kernel/gentoo-kernel notmpfs.conf
EOF
```

Estos no caben en el tmpfs. Si otro falla con `No space left on device`, añádelo a la lista.

### Seguridad de Portage

Por si te lo preguntas: aunque emerge se ejecute como root, cada paquete se compila **encerrado**: con el usuario `portage` sin privilegios (`userpriv`), sin poder escribir fuera de su carpeta (`sandbox`), **sin internet** (`network-sandbox`) y aislado de otros procesos (`ipc-sandbox`).

### zsh

```sh
emerge --oneshot app-eselect/eselect-repository dev-vcs/git
eselect repository enable guru
emaint sync --repo guru
emerge -av app-shells/zsh app-shells/zsh-completions app-shells/gentoo-zsh-completions \
    app-shells/zsh-autosuggestions app-shells/zsh-syntax-highlighting \
    app-shells/fzf app-shells/zoxide
```

`zsh-autosuggestions` está en **GURU**, el repositorio de la comunidad. Tiene revisión, pero no la misma confianza que el oficial. Si no lo quieres, quítalo de la lista.

| Paquete | Qué hace |
|---|---|
| `zsh-completions`, `gentoo-zsh-completions` | Autocompletado con Tab, también de emerge y eselect |
| `zsh-autosuggestions` | Sugiere en gris el comando según tu historial |
| `zsh-syntax-highlighting` | Pinta en rojo los comandos que no existen |
| `fzf` | Ctrl+R busca en el historial escribiendo trozos |
| `zoxide` | `z carpeta` te lleva a carpetas que ya has visitado |

El `.zshrc` de plantilla para usuarios nuevos:

```sh
cat > /etc/skel/.zshrc <<'EOF'
HISTFILE=~/.zsh_history
HISTSIZE=50000
SAVEHIST=50000
setopt EXTENDED_HISTORY INC_APPEND_HISTORY SHARE_HISTORY HIST_IGNORE_SPACE HIST_IGNORE_DUPS

autoload -Uz compinit && compinit
zstyle ':completion:*' menu select
autoload -Uz promptinit && promptinit && prompt gentoo
bindkey -e

source <(fzf --zsh)
eval "$(zoxide init zsh)"

for f in /usr/share/zsh/site-functions/zsh-autosuggestions.zsh \
         /usr/share/zsh/site-contrib/zsh-autosuggestions/zsh-autosuggestions.zsh; do
  [[ -r $f ]] && source $f && break
done
for f in /usr/share/zsh/site-functions/zsh-syntax-highlighting.zsh \
         /usr/share/zsh/site-contrib/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh; do
  [[ -r $f ]] && source $f && break
done
EOF
```

`HIST_IGNORE_SPACE`: los comandos que empiezan por un espacio no se guardan en el historial. El de colores, siempre el último.

### Usuario y sudo

```sh
sed -i 's/^#\?HOME_MODE.*/HOME_MODE\t0700/' /etc/login.defs
passwd
useradd -m -G wheel -s /bin/zsh tuusuario
passwd tuusuario
emerge app-admin/sudo
EDITOR=nano visudo
```

- **`HOME_MODE 0700`**: por defecto, cualquier usuario del sistema puede entrar en las carpetas personales de los demás y leer sus archivos. Con esto, cada carpeta nace solo para su dueño. Revisa también la tuya en tu PC: `ls -ld ~`, y si no es `drwx------`, `chmod 700 ~`.
- **Solo el grupo `wheel`**: con systemd, `logind` ya da acceso al sonido, la gráfica y el teclado al usuario que tiene la sesión. Los grupos `audio`, `video` e `input` de las guías antiguas sobran en una VM, y `audio` permite usar el micrófono incluso por SSH. En un PC real con NVIDIA o reglas especiales para mandos, puede que necesites `video` o `input`: mira antes qué depende de cada grupo.
- En **visudo**, quita el `#` de `%wheel ALL=(ALL:ALL) ALL` y **guarda**. visudo comprueba la sintaxis: si editas `sudoers` a mano y te equivocas, te quedas sin sudo.
- Las contraseñas son provisionales: el objetivo es usar la llave FIDO2.

```sh
grep -n '^%wheel' /etc/sudoers
visudo -c
id tuusuario
ls -ld /home/tuusuario
```

---

## Ep. 10: El kernel en un solo archivo

**Al acabar:** el kernel compilado, sus módulos firmados y un **UKI** firmado en la ESP.

**El problema del arranque clásico:** el kernel, el initramfs y la línea de arranque van sueltos. Se puede firmar el kernel, pero el initramfs y la línea se pueden cambiar sin que nadie lo note: alguien con acceso a la ESP podría modificar el initramfs para robar la clave del disco, o añadir `init=/bin/sh` a la línea para entrar como root. Un **UKI** junta las tres piezas en un solo archivo y se firma entero.

### Clave de firma de módulos

```sh
mkdir -p /etc/kernel/certs && cd /etc/kernel/certs
openssl req -new -nodes -utf8 -sha256 -x509 -days 36500 \
    -subj "/CN=Firma de modulos gentoo-blindado" \
    -outform PEM -keyout signing_key.pem -out signing_key.x509
chmod 600 signing_key.pem
chmod 700 /etc/kernel/certs
cd /
```

- El kernel solo cargará módulos firmados con esta clave.
- `-nodes`: sin contraseña, porque Portage firma solo en cada compilación. La protección es que solo root la lee y el disco está cifrado.
- Haz una copia cifrada.

### Claves de Secure Boot

```sh
emerge app-crypt/sbctl
sbctl create-keys
```

Tres parejas de claves, de arriba abajo:

| Clave | Para qué |
|---|---|
| **PK** (Platform Key) | La del dueño. Solo autoriza cambios en la KEK |
| **KEK** (Key Exchange Key) | Autoriza cambios en la db |
| **db** (Signature Database) | Firma lo que arranca: systemd-boot y los UKI |

Todavía **no** se meten en el firmware: eso es el ep. 12.

### Decírselo a Portage

```sh
cat >> /etc/portage/make.conf <<'EOF'

MODULES_SIGN_KEY="/etc/kernel/certs/signing_key.pem"
MODULES_SIGN_CERT="/etc/kernel/certs/signing_key.x509"
MODULES_SIGN_HASH="sha512"
SECUREBOOT_SIGN_KEY="/var/lib/sbctl/keys/db/db.key"
SECUREBOOT_SIGN_CERT="/var/lib/sbctl/keys/db/db.pem"
EOF
grep -n SIGN /etc/portage/make.conf
```

**`>>` añade al final. Con un solo `>` borrarías el make.conf entero.**

### Cómo se monta el arranque

```sh
cat > /etc/portage/package.use/arranque <<'EOF'
sys-kernel/installkernel dracut systemd systemd-boot uki ukify
sys-apps/systemd boot ukify secureboot fido2 tpm cryptsetup
EOF
```

- **installkernel** se ejecuta cada vez que se instala un kernel: crea el initramfs con **dracut**, monta el UKI con **ukify**, lo firma y lo deja donde lo busca **systemd-boot**.
- **systemd**: `boot` (systemd-boot), `ukify`, `secureboot` (firma systemd-boot), `fido2`, `tpm` y `cryptsetup` (abrir el disco con llave y TPM).

### La línea de arranque

```sh
LUKS=$(blkid -s UUID -o value /dev/vda2)
BTRFS=$(blkid -s UUID -o value /dev/mapper/gentoo_crypt)
echo "rd.luks.name=$LUKS=gentoo_crypt root=UUID=$BTRFS rootflags=subvol=@,compress=zstd:3,ssd rw quiet" > /etc/kernel/cmdline
```

- `rd.luks.name`: el initramfs abre la partición con ese UUID y la llama `gentoo_crypt`. Por eso no hace falta `crypttab`.
- Aquí sí van los dos UUID: el del **LUKS** para abrir y el del **btrfs** para montar.
- `subvol=@` es imprescindible. Nada de TRIM, llave ni TPM: eso va en la cabecera del LUKS.

### kernel-install, ukify y dracut

```sh
cat > /etc/kernel/install.conf <<'EOF'
layout=uki
initrd_generator=dracut
uki_generator=ukify
EOF

cat > /etc/kernel/uki.conf <<'EOF'
[UKI]
SecureBootPrivateKey=/var/lib/sbctl/keys/db/db.key
SecureBootCertificate=/var/lib/sbctl/keys/db/db.pem
EOF

mkdir -p /etc/dracut.conf.d
cat > /etc/dracut.conf.d/10-gentoo-blindado.conf <<'EOF'
hostonly="yes"
add_dracutmodules+=" crypt systemd-cryptsetup tpm2-tss fido2 "
EOF

echo gentoo > /etc/kernel/entry-token
```

- `hostonly`: el initramfs solo lleva lo que necesita esta máquina.
- Los espacios dentro de las comillas de `add_dracutmodules` son a propósito.
- `entry-token`: los UKI se llamarán `gentoo-<versión>.efi` en vez de llevar el machine-id delante.

### Compilar

```sh
emerge -av app-crypt/sbsigntools app-crypt/tpm2-tools sys-kernel/installkernel sys-apps/systemd
emerge -av sys-kernel/gentoo-kernel
```

- **sbsigntools**: ukify firma con `sbsign`. Sin él, el UKI saldría sin firmar.
- **tpm2-tools**: lo necesita el módulo `tpm2-tss` de dracut.
- **gentoo-kernel**: el kernel de distribución, con configuración completa. Es lo que más tarda.

### Comprobar

```sh
ls /lib/modules/
modinfo -F signer $(find /lib/modules/*/ -name '*.ko*' | head -n1)
ls -lh /efi/EFI/Linux/
sbctl verify
ukify inspect /efi/EFI/Linux/gentoo-*.efi | head -40
```

- `modinfo` tiene que decir `Firma de modulos gentoo-blindado`. (Ojo: algunos drivers, como `virtio_blk`, van integrados en el kernel y no son módulos.)
- En `/efi/EFI/Linux/`, un `gentoo-<versión>.efi` de unos 50 MB, **firmado** según `sbctl verify`.
- `ukify inspect` enseña las secciones: `.linux`, `.initrd` y `.cmdline`.

---

## Ep. 11: Gestor de arranque y primer arranque

**Al acabar:** la VM arranca sola desde su disco.

### systemd-boot

```sh
bootctl install --graceful
cat > /efi/loader/loader.conf <<'EOF'
default gentoo-*
timeout 3
editor no
EOF
sbctl verify
```

- `--graceful`: en un chroot, si no puede escribir alguna variable EFI, avisa y sigue.
- Instala la versión **firmada por Portage** (`systemd-bootx64.efi.signed`) y una copia de reserva en `EFI/BOOT/BOOTX64.EFI`.
- `default gentoo-*`: arranca el UKI más nuevo. `editor no`: nadie puede cambiar la línea de arranque desde el menú.
- **`sbctl verify` tiene que dar los tres firmados**: `BOOTX64.EFI`, `systemd-bootx64.efi` y el UKI. Si alguno no lo está, no sigas: con Secure Boot activado, no arrancaría.

### Red y SSH

```sh
mkdir -p /etc/systemd/network
cat > /etc/systemd/network/20-cable.network <<'EOF'
[Match]
Name=en*

[Network]
DHCP=yes
EOF
command -v sshd || emerge net-misc/openssh
systemctl enable systemd-networkd systemd-resolved systemd-timesyncd sshd
```

### Lo último en el chroot

```sh
ln -sf ../run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
```

Esto lo último: dentro del chroot te deja sin DNS.

### Salir y arrancar

⚠️ **Línea a línea:**

```sh
exit
cat /etc/hostname
cd /
umount -R /mnt/gentoo
cryptsetup close gentoo_crypt
poweroff
```

- `cat /etc/hostname` comprueba que has salido (tiene que decir `livecd`).
- `cd /` porque no se puede desmontar una carpeta desde dentro de ella.

En tu PC:

```sh
sudo virsh change-media gentoo-blindado sda --eject --config
sudo virsh start gentoo-blindado
```

Verás el menú de systemd-boot y la petición de la contraseña del LUKS.

### Entrar por SSH

```sh
virsh -c qemu:///system domifaddr gentoo-blindado
ssh tuusuario@IP_DE_LA_VM
```

- La IP será seguramente **distinta** de la del live.
- Si sale **REMOTE HOST IDENTIFICATION HAS CHANGED**, es porque esa IP la tuvo el live, con otras claves. Comprueba la huella en la consola de la VM y luego `ssh-keygen -R IP_DE_LA_VM`.
- Para fijar la IP, resérvala para la MAC de la VM (la ves en `virsh dumpxml`):

```sh
sudo virsh net-update default add ip-dhcp-host \
  "<host mac='52:54:00:XX:XX:XX' ip='192.168.122.150'/>" --live --config
```

### Comprobar

```sh
sudo bootctl status | head -25
findmnt /
systemctl --failed
```

- `Secure Boot: disabled (setup)`: todavía sin claves.
- **`Measured UKI: yes`**: el UKI se ha medido en el TPM (PCR 11). Es lo que usaremos en el ep. 13.
- Sin sudo, `bootctl` da *Permiso denegado*: es el `umask=0077` de la ESP funcionando.
- `systemctl --failed` no debería sacar nada.

---

## Ep. 12: Secure Boot con tus claves

**Al acabar:** el firmware solo arranca lo que has firmado tú.

```sh
sudo sbctl status
sudo sbctl verify
```

`Setup Mode: Enabled`, `Vendor Keys: none` y los tres archivos firmados.

### En una VM: quitar la Option ROM de la red

Si `sbctl enroll-keys` dice **Found OptionROM in the bootchain**, es el firmware de arranque por red (PXE) de la tarjeta virtio de QEMU. No hace falta. Apaga la VM y, en tu PC:

```sh
sudo env EDITOR=nano virsh edit gentoo-blindado
```

Dentro del bloque `<interface type='network'>`, antes de `</interface>`:

```xml
<rom enabled='no'/>
```

### En un PC real: las claves de Microsoft

Las tarjetas gráficas (y algunas de red) traen su propio firmware firmado por **Microsoft**. Si solo metes tus claves, puede que te quedes **sin imagen** al encender. Y si tienes Windows en el mismo PC, también necesita las claves de Microsoft. En un PC real usa:

```sh
sudo sbctl enroll-keys --microsoft
```

No uses `--yes-this-might-brick-my-machine` a la ligera: el nombre lo dice todo.

### Meter las claves

Haz antes una copia de la VM (disco, NVRAM y estado del TPM). Luego:

```sh
sudo sbctl enroll-keys
sudo sbctl status
sudo reboot
```

- Al grabar la PK, el firmware sale del modo setup. Si lo repites, dirá *Your system is not in Setup Mode!*: es la protección que impide que alguien cambie tus claves.
- `Secure Boot` sigue saliendo `Disabled` hasta reiniciar.

### Comprobar

```sh
sudo sbctl status
sudo bootctl status | grep -i 'secure boot'
cat /sys/kernel/security/lockdown
```

- `Setup Mode: Disabled`, `Secure Boot: Enabled`, `Vendor Keys: none`.
- `Secure Boot: enabled (user)`.
- `lockdown` en `[integrity]`: el kernel no carga módulos sin firmar.

Prueba a meter otra vez la ISO de Gentoo y arrancar: el firmware la rechazará.

---

## Ep. 13: TPM y llave FIDO2

**Al acabar:** el disco se abre solo, pero **únicamente** si arranca un UKI firmado por ti con Secure Boot activo. Además, con una llave FIDO2 y con una clave de recuperación.

**Cómo funciona:** el TPM guarda medidas del arranque en registros **PCR**. Se le da un secreto y se le dice: "solo lo devuelves si los PCR valen tal cosa".

- **PCR 7**: el estado de Secure Boot.
- **PCR 11**: el UKI que arranca. Atarlo a un valor fijo se rompería con cada kernel nuevo. Por eso usamos una **política firmada**: el TPM acepta cualquier UKI que traiga una firma de PCR hecha con tu clave.

### Pasar la llave a la VM

En tu PC (necesitas `usbutils` para `lsusb`):

```sh
lsusb
```

Apunta los dos números de tu llave (fabricante:modelo). Crea el archivo, por ejemplo para una YubiKey 5 (`1050:0407`):

```sh
cat > ~/llave.xml <<'EOF'
<hostdev mode='subsystem' type='usb' managed='yes'>
  <source>
    <vendor id='0x1050'/>
    <product id='0x0407'/>
  </source>
</hostdev>
EOF
virsh -c qemu:///system attach-device gentoo-blindado ~/llave.xml --live
```

- O en virt-manager: **Añadir hardware → Dispositivo USB del anfitrión**.
- **Mientras la llave está en la VM, tu PC no la ve.** Si usas una llave para sudo en tu PC, pasa otra a la VM.
- Con una **YubiKey** (que también tiene tarjeta inteligente y GPG), antes de pasarla, suéltala en tu PC:
  ```sh
  sudo systemctl mask --runtime --now pcscd.socket pcscd.service
  gpgconf --kill scdaemon
  ```
  y al devolverla: `sudo systemctl unmask --runtime pcscd.socket pcscd.service`.

### Llave y clave de recuperación

En la VM:

```sh
sudo systemd-cryptenroll /dev/vda2 --fido2-device=list
sudo systemd-cryptenroll /dev/vda2 --fido2-device=auto --fido2-with-client-pin=yes --fido2-with-user-presence=yes
sudo systemd-cryptenroll /dev/vda2 --recovery-key
```

- Cada comando pide algo que ya abra el disco (la contraseña provisional) y luego el PIN y el toque de la llave.
- La **clave de recuperación** sale una sola vez. **Apúntala en papel.** Nunca en un archivo, nunca en un vídeo. Si alguien la ve: `--wipe-slot=recovery` y genera otra.

### Firmar los PCR

```sh
sudo emerge -av dev-python/cryptography
sudo ukify genkey \
  --pcr-private-key=/etc/systemd/tpm2-pcr-private-key.pem \
  --pcr-public-key=/etc/systemd/tpm2-pcr-public-key.pem
sudo chmod 600 /etc/systemd/tpm2-pcr-private-key.pem
ls -l /etc/systemd/tpm2-pcr-*.pem
```

Solo si existen las dos claves, como root:

```sh
cat >> /etc/kernel/uki.conf <<'EOF'

[PCRSignature:initrd]
PCRPrivateKey=/etc/systemd/tpm2-pcr-private-key.pem
PCRPublicKey=/etc/systemd/tpm2-pcr-public-key.pem
Phases=enter-initrd
EOF
emerge --config sys-kernel/gentoo-kernel
sbctl verify
reboot
```

`Phases=enter-initrd`: la firma solo vale mientras se está en el initramfs. Con el sistema ya arrancado, el TPM no entrega la clave aunque se la pidan.

### Atar el TPM

```sh
sudo systemd-cryptenroll /dev/vda2 \
  --tpm2-device=auto \
  --tpm2-pcrs=7 \
  --tpm2-public-key=/etc/systemd/tpm2-pcr-public-key.pem \
  --tpm2-public-key-pcrs=11
```

### Comprobar

```sh
sudo cryptsetup luksDump /dev/vda2 | grep -E 'systemd-|tpm2-hash-pcrs|tpm2-pubkey-pcrs'
sudo reboot
```

Ranuras `systemd-fido2`, `systemd-recovery` y `systemd-tpm2` (con `tpm2-hash-pcrs: 7` y `tpm2-pubkey-pcrs: 11`). Al reiniciar, **no pide nada**.

### Opcional: sin contraseñas

Solo cuando hayas comprobado que abren la llave y la clave de recuperación:

```sh
sudo systemd-cryptenroll /dev/vda2 --wipe-slot=password
```

Y haz una **copia nueva de la cabecera**, porque la del ep. 5 todavía abre el disco con la contraseña. Borra la antigua.

---

## Ep. 14: Escritorio y remate

**Al acabar:** Plasma con 3D, agentes de la VM, cortafuegos, SSH con llave, auditoría e instantáneas.

### Plasma y los agentes

```sh
sudo emerge -av kde-plasma/plasma-meta kde-apps/konsole kde-apps/dolphin net-misc/networkmanager \
    app-emulation/spice-vdagent app-emulation/qemu-guest-agent x11-apps/mesa-progs
sudo systemctl disable systemd-networkd
sudo systemctl enable NetworkManager sddm spice-vdagentd qemu-guest-agent
sudo reboot
```

- **spice-vdagent**: el ratón va sin retraso, y puedes copiar y pegar entre tu PC y la VM.
- **qemu-guest-agent**: `virsh shutdown` apaga limpio y el host puede consultar la VM (`virsh guestinfo gentoo-blindado`).

### Aceleración 3D

> La explicación completa, con todos los errores y sus soluciones, está en [vm-nvidia-aceleracion-3d.md](vm-nvidia-aceleracion-3d.md). Aquí va el resumen.

Si al arrastrar ventanas se rompen las letras o el scroll deja restos, Plasma está pintando **por software**. Compruébalo en la VM:

```sh
glxinfo -B | grep -E 'renderer|Accelerated'
sudo dmesg | grep features
```

Si sale `llvmpipe` o `-virgl`, la gráfica virtual no tiene 3D. Con la VM apagada, en `virsh edit`, el bloque de vídeo:

```xml
<video>
  <model type='virtio' heads='1' primary='yes'>
    <acceleration accel3d='yes'/>
  </model>
</video>
```

Y la pantalla, **con gráfica AMD o Intel en el host** (el camino directo, el más rápido):

```xml
<graphics type='spice'>
  <listen type='none'/>
  <gl enable='yes' rendernode='/dev/dri/renderD128'/>
</graphics>
```

**Con NVIDIA en el host** (y escritorio Wayland), el visor sale en negro con el camino directo. Lo que funciona:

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

- `egl-headless`: QEMU dibuja con tu gráfica en segundo plano, y la pantalla SPICE normal lo muestra.
- `compression='off'` y `streaming mode='all'`: sin bordes de trozos comprimidos, y lo que se mueve va como vídeo continuo.

Además, con NVIDIA, libvirt no deja a QEMU ver los dispositivos del driver (`EGL_NOT_INITIALIZED`). Añade al final de `/etc/libvirt/qemu.conf` en tu PC:

```
cgroup_device_acl = [
    "/dev/null", "/dev/full", "/dev/zero",
    "/dev/random", "/dev/urandom",
    "/dev/ptmx", "/dev/kvm", "/dev/userfaultfd",
    "/dev/nvidiactl", "/dev/nvidia0", "/dev/nvidia-modeset",
    "/dev/dri/renderD128"
]
```

QEMU tiene que poder usar esos dispositivos, que son del grupo `video`. Deja el usuario por defecto de libvirt (en Gentoo, `qemu`, sin tocar las líneas `user` y `group` de `qemu.conf`) y añádelo al grupo: `sudo usermod -aG video qemu`. No pongas `user = "root"`: funciona, pero si alguien escapara de una VM, tendría root en tu PC.

Después, en tu PC:

```sh
sudo rm -f /var/cache/libvirt/qemu/capabilities/*.xml
sudo systemctl restart libvirtd
virsh -c qemu:///system start gentoo-blindado
sudo grep -oE 'virtio-vga[-a-z]*' /var/log/libvirt/qemu/gentoo-blindado.log | tail -n 1
```

Tiene que salir **`virtio-vga-gl`**. Si sale solo `virtio-vga`, quita cualquier `device='virtio-vga'` de la línea `<model>` del XML.

En la VM, como tu usuario, para que KWin redibuje la pantalla entera (con virtio deja restos de las ventanas):

```sh
mkdir -p ~/.config/environment.d
echo 'KWIN_USE_BUFFER_AGE=0' > ~/.config/environment.d/kwin-vm.conf
```

Y menos animaciones, en Konsole dentro del escritorio:

```sh
kwriteconfig6 --file kdeglobals --group KDE --key AnimationDurationFactor 0
kwriteconfig6 --file kwinrc --group Plugins --key blurEnabled false
kwriteconfig6 --file kwinrc --group Plugins --key wobblywindowsEnabled false
```

Cierra la sesión y vuelve a entrar.

Con NVIDIA en el host, **desactiva el VRR** (sincronización adaptativa) del escritorio del host mientras uses la VM: con él, a pantalla completa, la VM da tirones.

En virt-manager: **Ver → Escalar pantalla → Siempre** y **Preferencias → Consola → Redimensionar el invitado con la ventana → Desactivado**, con la VM a **1920×1080**. Si no, a pantalla completa la VM se pone a 4K y va mucho más lenta.

### Compartir archivos con el host

Copiar y pegar texto ya funciona con `spice-vdagent`. Para tener una **carpeta compartida** entre tu PC y la VM, con **virtiofs**, sigue la sección [Compartir archivos y portapapeles](vm-nvidia-aceleracion-3d.md#compartir-archivos-y-portapapeles).

### Cortafuegos

```sh
sudo emerge net-firewall/nftables
```

`/etc/firewall.nft`:

```
#!/usr/sbin/nft -f
table inet filtro
delete table inet filtro

table inet filtro {
    chain input {
        type filter hook input priority filter; policy drop;

        ct state established,related accept
        ct state invalid drop
        iif "lo" accept
        meta l4proto { icmp, ipv6-icmp } accept

        udp sport 67 udp dport 68 accept
        ip6 saddr fe80::/10 udp sport 547 udp dport 546 accept
        ip saddr 192.168.122.0/24 tcp dport 22 accept
    }
}
```

Todo lo que entra se descarta, salvo las respuestas a lo que tú pides, el ping, el DHCP y SSH desde la red de las VMs.

Pruébalo con **red de seguridad**:

```sh
sudo nft -c -f /etc/firewall.nft
sudo systemd-run --on-active=120 --unit=fw-rescate /usr/sbin/nft delete table inet filtro
sudo nft -f /etc/firewall.nft
ping -c3 gentoo.org
sudo systemctl stop fw-rescate.timer
```

Si te quedas sin red, en 2 minutos las reglas se borran solas. Para cargarlo en cada arranque, crea un servicio `oneshot` que ejecute `nft -f /etc/firewall.nft` antes de `network-pre.target`.

### Blindar el kernel

`/etc/sysctl.d/90-blindaje.conf`:

```
kernel.kptr_restrict = 2
kernel.unprivileged_bpf_disabled = 1
net.core.bpf_jit_harden = 2
dev.tty.ldisc_autoload = 0
fs.protected_fifos = 2
fs.protected_regular = 2
fs.suid_dumpable = 0
kernel.sysrq = 176
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0
```

```sh
sudo sysctl --system
```

`kernel.sysrq = 176` deja solo las combinaciones para guardar a disco y reiniciar si el sistema se cuelga: Alt + ImprPant y, sin soltar, S, U, B.

### SSH solo con llave FIDO2

Desde tu PC, con una clave `-sk` (FIDO2):

```sh
ssh-copy-id -i ~/.ssh/id_ed25519_sk.pub tuusuario@IP_DE_LA_VM
```

Comprueba que entras con la llave. Luego, en la VM, `/etc/ssh/sshd_config.d/10-blindado.conf`:

```
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
AuthenticationMethods publickey
PubkeyAcceptedAlgorithms sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com
PubkeyAuthOptions touch-required
AllowUsers tuusuario
X11Forwarding no
MaxAuthTries 3
```

```sh
sudo sshd -t && sudo systemctl reload sshd
```

Deja una sesión SSH abierta antes de recargar, por si acaso.

### Auditoría

```sh
sudo emerge app-forensics/lynis
sudo lynis audit system
```

Lynis no cambia nada: revisa y da consejos. Muchos son para servidores y no aplican.

### Instantánea antes de cada actualización

`/usr/local/sbin/actualizar`:

```bash
#!/bin/bash
set -e
foto=/.snapshots/antes-$(date +%Y%m%d-%H%M)
btrfs subvolume snapshot -r / "$foto"
echo "Instantánea: $foto"
emerge --sync
emerge -avuDN @world
ls -1d /.snapshots/antes-* | head -n -10 | xargs -r -n1 btrfs subvolume delete
```

```sh
sudo chmod 755 /usr/local/sbin/actualizar
sudo actualizar
```

Una instantánea de solo lectura antes de cada actualización, y se guardan las 10 últimas. Actualiza una vez a la semana, cuando no vayas a usar el PC, y déjalo trabajando.

---

## Problemas frecuentes

| Síntoma | Causa y solución |
|---|---|
| `virsh edit`: no se encontró `vi` | sudo limpia el `EDITOR`. Usa `sudo env EDITOR=nano virsh edit …` |
| Los cambios de `virsh edit` no se aplican | Hay que apagar la VM del todo y volver a arrancarla |
| `setlocale: unsupported locale setting` | Aún no has generado los idiomas (ep. 9) |
| SSH: `No route to host` | La IP de la VM ha cambiado: `virsh domifaddr` |
| SSH: `REMOTE HOST IDENTIFICATION HAS CHANGED` | Otra máquina (o el live) tuvo esa IP. Comprueba la huella y `ssh-keygen -R IP` |
| Pegué varios comandos y solo se ejecutó el primero | Había un `exit`. Comandos de uno en uno |
| `target is busy` al desmontar | Estás dentro de `/mnt/gentoo`: `cd /` |
| `No space left on device` al compilar | El paquete no cabe en el tmpfs: añádelo a `package.env/notmpfs` |
| dracut: `Module 'tpm2-tss' cannot be installed` | Falta `app-crypt/tpm2-tools` |
| El UKI se llama con el machine-id delante | Falta `/etc/kernel/entry-token` |
| `… is not in the sudoers file` | La línea `%wheel` de visudo no se guardó |
| `sbctl verify`: systemd-boot `not signed` | systemd vino de otra máquina, firmado con otras claves. Compílalo en la VM |
| `Found OptionROM in the bootchain` | En la VM, `<rom enabled='no'/>` en la red. En un PC real, `--microsoft` |
| `ukify genkey`: `No module named 'cryptography'` | Instala `dev-python/cryptography` |
| `No FIDO2 devices found` en la VM | El host tiene la llave agarrada: para `pcscd` y `scdaemon` y vuelve a pasarla |
| Ventanas rotas, `llvmpipe` | Falta el 3D: ep. 14 |
| `EGL_NOT_INITIALIZED` al arrancar la VM | NVIDIA: `cgroup_device_acl` en `qemu.conf` |
| Pantalla negra con `gl enable='yes'` | NVIDIA + Wayland: usa `egl-headless` |
| Ratón con retraso, ventanas que se enganchan | Falta `spice-vdagent` en la VM |
| Va mucho peor a pantalla completa | La VM se pone a 4K: escala la pantalla en virt-manager y fija 1080p |
| Colisión con `/usr/bin/bc` | Archivos huérfanos: Portage los sobrescribe, no pasa nada |

---

## Enlaces

- [Gentoo Handbook AMD64](https://wiki.gentoo.org/wiki/Handbook:AMD64)
- [Firmas de Gentoo](https://www.gentoo.org/downloads/signatures/)
- [Wiki: Dm-crypt](https://wiki.gentoo.org/wiki/Dm-crypt) y [Wiki: Btrfs](https://wiki.gentoo.org/wiki/Btrfs)
- [Wiki: Binary package guide](https://wiki.gentoo.org/wiki/Binary_package_guide)
- [Wiki: Unified kernel image](https://wiki.gentoo.org/wiki/Unified_kernel_image) y [Wiki: Secure Boot](https://wiki.gentoo.org/wiki/Secure_Boot)
- [Wiki: Signed kernel module support](https://wiki.gentoo.org/wiki/Signed_kernel_module_support)
- [Wiki: systemd-boot](https://wiki.gentoo.org/wiki/Systemd/systemd-boot)
- [Wiki: GURU](https://wiki.gentoo.org/wiki/Project:GURU)
- [sbctl: FAQ de las Option ROM](https://github.com/Foxboron/sbctl/wiki/FAQ#option-rom)
- [libvirt: Domain XML format](https://libvirt.org/formatdomain.html)
- Manuales: `man qemu-img`, `man virt-install`, `man sfdisk`, `man cryptsetup`, `man mkfs.btrfs`, `man 5 btrfs`, `man tar`, `man systemd-cryptenroll`, `man ukify`, `man sbctl`, `man nft`, `man virsh`.

---

*Si encuentras un error, abre un issue en este repositorio.*
