# Después de instalar: seguridad real, emergencias y mantenimiento

Parte de la serie [Gentoo blindado](guia-gentoo-blindado.md). Ya tienes el sistema montado. Aquí está lo que conviene saber para **usarlo durante años sin sustos**:

1. [Qué protege este montaje y qué no](#qué-protege-este-montaje-y-qué-no)
2. [Plan de emergencia](#plan-de-emergencia)
3. [Mantenimiento](#mantenimiento)
4. [Cómo leer un error](#cómo-leer-un-error)
5. [Comprobarlo todo de una vez](#comprobarlo-todo-de-una-vez)
6. [Glosario](#glosario)

En los comandos, cambia `/dev/vda2` por tu partición cifrada si no es esa. La ves con `lsblk -f` (la de tipo `crypto_LUKS`).

---

## Qué protege este montaje y qué no

Ningún sistema es invulnerable. Saber **contra qué te protege** evita la falsa sensación de seguridad.

### Te protege de

| Situación | Por qué estás protegido |
|---|---|
| Te roban el PC o el disco, **apagado** | El disco está cifrado. Sacarlo y conectarlo en otro ordenador no sirve de nada |
| Alguien arranca tu PC con un pendrive | Secure Boot solo arranca lo que has firmado tú |
| Alguien modifica el arranque para robarte la clave del disco (*evil maid*) | El UKI está firmado entero. Si se toca, no arranca, y el TPM no suelta la clave |
| Alguien cambia la línea de arranque para entrar como root | Va dentro del UKI firmado y el editor del menú está desactivado |
| Un módulo del kernel malicioso | El kernel solo carga módulos firmados con tu clave |
| Te roban la contraseña de una web o de SSH | Con llave FIDO2 no hay contraseña que robar, y la llave comprueba el dominio |
| Vendes el disco o lo mandas a garantía | Está cifrado: nadie puede leerlo |

### No te protege de

| Situación | Qué hacer |
|---|---|
| **El PC encendido y sin bloquear** | Con el sistema arrancado, el disco está abierto. Bloquea siempre la pantalla (Meta+L) y activa el bloqueo automático |
| **Un programa malicioso que ejecutas tú** | Tiene tus permisos y ve todos tus archivos. Instala solo de fuentes de confianza y no ejecutes cosas como root sin saber qué hacen |
| **Una web falsa en la que escribes tus datos** | La llave FIDO2 te protege al iniciar sesión, pero no si escribes tu tarjeta o tus datos en una web falsa |
| **Que te roben el PC apagado y adivinen tu contraseña** | Ver abajo: con el TPM, el PC arranca solo hasta la pantalla de inicio de sesión |
| **Que pierdas todas tus llaves y la clave de recuperación** | Nadie puede abrir el disco, tú tampoco. Copias de seguridad y dos llaves |
| **Que el disco se rompa** | El cifrado no es una copia de seguridad. Haz copias |

### Lo importante del TPM

Con el desbloqueo automático por TPM, si te roban el PC **apagado**, al encenderlo **arranca solo hasta la pantalla de inicio de sesión**: el TPM ve que el arranque es el tuyo y abre el disco. A partir de ahí, la única barrera es tu **contraseña de usuario** o tu **llave**.

Es muy cómodo y, con una buena contraseña o con llave, es seguro para casi todo el mundo. Si quieres más, puedes pedir **también un PIN al arrancar**: el disco solo se abre con el TPM **y** el PIN.

```sh
sudo systemd-cryptenroll /dev/vda2 --wipe-slot=tpm2
sudo systemd-cryptenroll /dev/vda2 \
  --tpm2-device=auto \
  --tpm2-with-pin=yes \
  --tpm2-pcrs=7 \
  --tpm2-public-key=/etc/systemd/tpm2-pcr-public-key.pem \
  --tpm2-public-key-pcrs=11
```

- `--wipe-slot=tpm2` borra la ranura del TPM que tenías.
- `--tpm2-with-pin=yes` pide un PIN al arrancar. El TPM bloquea los intentos si alguien prueba muchos PIN.

---

## Plan de emergencia

**Imprime esta sección** y guárdala junto a la llave de reserva y la clave de recuperación.

### Antes de que pase nada: ten esto preparado

- [ ] **Dos llaves FIDO2** registradas en todo: LUKS, SSH, sudo, webs.
- [ ] La **clave de recuperación del LUKS**, en papel, en un sitio seguro.
- [ ] En un **pendrive cifrado**, guardado aparte:
  - la copia de la **cabecera del LUKS** (`cryptsetup luksHeaderBackup`);
  - las **claves de Secure Boot** (`/var/lib/sbctl/keys/`);
  - la **clave de firma de módulos** (`/etc/kernel/certs/`);
  - la **clave de firma de PCR** (`/etc/systemd/tpm2-pcr-*.pem`);
  - la **clave maestra de GPG**, si usas GPG.
- [ ] **Copias de seguridad** de tus datos, en otro disco.

Para hacer la copia de las claves en el pendrive cifrado (montado en `/mnt/pendrive`):

```sh
sudo tar -czf /mnt/pendrive/claves-$(hostname)-$(date +%Y%m%d).tar.gz \
  /var/lib/sbctl/keys /etc/kernel/certs /etc/systemd/tpm2-pcr-*.pem
sudo cryptsetup luksHeaderBackup /dev/vda2 \
  --header-backup-file /mnt/pendrive/luks-cabecera-$(hostname)-$(date +%Y%m%d).img
```

### Has perdido una llave

Con la otra llave, o con la clave de recuperación:

```sh
sudo systemd-cryptenroll /dev/vda2
```

Muestra las ranuras del LUKS con su número y su tipo. Borra la de la llave perdida (cambia `N` por su número):

```sh
sudo systemd-cryptenroll /dev/vda2 --wipe-slot=N
```

Y en todo lo demás:

- **sudo (pam_u2f):** quita su entrada de `/etc/u2f_mappings`.
- **SSH:** quita su línea de `~/.ssh/authorized_keys` en cada servidor.
- **Webs:** elimínala en la seguridad de cada cuenta.
- **Compra otra** y regístrala en todo, para volver a tener dos.

### Has olvidado el PIN de la llave

- El **PIN de FIDO2** se bloquea tras 8 intentos fallidos. La única salida es **resetear FIDO2**, que borra todas sus claves. Usa la otra llave y, después, vuelve a registrar la reseteada en todo.
- El **PIN de OpenPGP** se desbloquea con el **PIN de administrador**: `gpg --card-edit`, `admin`, `passwd`.

### Has actualizado la BIOS y el TPM ya no abre el disco

Es **normal**: la actualización cambia lo que mide el TPM (el PCR 7 o el 0) y el TPM, con razón, no reconoce el arranque. El sistema te pedirá la **llave** o la **clave de recuperación**. Entra y vuelve a registrar el TPM:

```sh
sudo systemd-cryptenroll /dev/vda2 --wipe-slot=tpm2
sudo systemd-cryptenroll /dev/vda2 \
  --tpm2-device=auto \
  --tpm2-pcrs=7 \
  --tpm2-public-key=/etc/systemd/tpm2-pcr-public-key.pem \
  --tpm2-public-key-pcrs=11
```

### Un kernel nuevo no arranca

1. Reinicia y, en el **menú de systemd-boot**, elige el **kernel anterior** con las flechas. Si el menú no sale, mantén pulsada la **barra espaciadora** al encender.
2. Ya dentro, mira qué falló:
   ```sh
   journalctl -b -1 -p err
   ```
   `-b -1` es el arranque anterior, el que falló.
3. Mientras lo arreglas, evita que se use el kernel nuevo, impidiendo que se actualice:
   ```sh
   echo ">sys-kernel/gentoo-kernel-$(uname -r | cut -d- -f1)" | sudo tee /etc/portage/package.mask/kernel
   ```

### Una actualización ha roto el sistema

Si actualizas con el script `actualizar` del ep. 14, antes de cada actualización hay una **instantánea** en `/.snapshots`. Para volver atrás hace falta arrancar un live (ver el caso siguiente), abrir el disco y:

```sh
cryptsetup open /dev/vda2 gentoo_crypt
mount /dev/mapper/gentoo_crypt /mnt
ls /mnt/@snapshots/
```

⚠️ **Línea a línea**, cambiando `FECHA` por la de la instantánea buena:

```sh
mv /mnt/@ /mnt/@roto
btrfs subvolume snapshot /mnt/@snapshots/antes-FECHA /mnt/@
umount /mnt
reboot
```

- `mv`: aparta el sistema roto, sin borrarlo, por si necesitas algo de él.
- `btrfs subvolume snapshot`: crea un `@` nuevo a partir de la instantánea. Las instantáneas son de solo lectura; la copia que hacemos, no.

Cuando todo vaya bien, borra el roto: `btrfs subvolume delete /mnt/@roto`.

### Necesitas arrancar un live con Secure Boot activado

El live de Gentoo no está firmado con tus claves, así que el firmware no lo deja arrancar. Para usarlo:

1. Entra en la **configuración del firmware** (en la VM, pulsa **Esc** al encender; en un PC real, la tecla de la BIOS) y **desactiva Secure Boot**. Tus claves siguen guardadas: solo deja de comprobarlas.
2. Arranca el live. Como Secure Boot está desactivado, el **TPM no abrirá el disco** (el PCR 7 ha cambiado): ábrelo con la **llave** o con la **clave de recuperación**.
3. Al terminar, **vuelve a activar Secure Boot** en el firmware. El TPM volverá a abrir el disco solo.

---

## Mantenimiento

### Cada semana: actualizar

Si usas el script del ep. 14:

```sh
sudo actualizar
```

Si no:

```sh
sudo emerge --sync
sudo emerge -avuDN @world
```

Déjalo trabajando en un momento en que no uses el PC.

### Después de cada actualización

```sh
eselect news read
sudo dispatch-conf
sudo emerge -a --depclean
```

| Comando | Para qué |
|---|---|
| `eselect news read` | Lee las **noticias de Gentoo**. A veces avisan de cambios que requieren hacer algo a mano. **No te las saltes** |
| `dispatch-conf` | Cuando un paquete trae una **configuración nueva**, Portage no machaca la tuya: deja la nueva al lado y espera a que decidas. `dispatch-conf` te enseña las diferencias de cada una y te pregunta |
| `emerge --depclean` | Quita los paquetes que ya no hacen falta, incluidos los **kernels antiguos** |

En `dispatch-conf`, las teclas principales:

| Tecla | Qué hace |
|---|---|
| `u` | Usar la configuración **nueva** |
| `z` | Quedarte con la **tuya** (descarta la nueva) |
| `m` | **Mezclar** las dos, línea a línea |
| `e` | Editar la nueva a mano |
| `n` | Dejarla para más adelante |

Si es un archivo que **nunca has tocado**, normalmente quieres la nueva (`u`). Si lo has cambiado tú (`make.conf`, `sudoers`, `fstab`…), mira bien las diferencias.

Si Portage dice que hay **bibliotecas preservadas**:

```sh
sudo emerge @preserved-rebuild
```

### Cada mes: limpieza

```sh
sudo emerge -av app-portage/gentoolkit
sudo eclean-dist --deep
sudo eclean-pkg --deep
df -h /efi
ls -lh /efi/EFI/Linux/
```

- `eclean-dist`: borra el código fuente descargado de versiones que ya no tienes. Pueden ser muchos gigas.
- `eclean-pkg`: lo mismo con los paquetes binarios.
- `/efi`: cada UKI ocupa unos 50 MB. Si ves muchos, `emerge --depclean` debería haberlos quitado junto con sus kernels.

### Cada mes: comprobar el disco

```sh
sudo btrfs scrub start -B /
sudo btrfs scrub status /
sudo btrfs device stats /
```

- **scrub** lee todos los datos y comprueba sus checksums. Si encuentra algo dañado en los metadatos, lo repara con la copia duplicada.
- **device stats** cuenta los errores de lectura, escritura y corrupción. Todo tiene que estar a **0**.

Para que se haga solo el primer domingo de cada mes:

```sh
sudo tee /etc/systemd/system/btrfs-scrub.service >/dev/null <<'EOF'
[Unit]
Description=Comprobar el btrfs de la raíz

[Service]
Type=oneshot
ExecStart=/usr/bin/btrfs scrub start -B /
EOF

sudo tee /etc/systemd/system/btrfs-scrub.timer >/dev/null <<'EOF'
[Unit]
Description=Comprobar el btrfs una vez al mes

[Timer]
OnCalendar=Sun *-*-01..07 03:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now btrfs-scrub.timer
systemctl list-timers btrfs-scrub.timer
```

`Persistent=true`: si el PC estaba apagado a esa hora, lo hace en el siguiente arranque.

### Cada dos años: las claves

Las subclaves de GPG de la [guía de llaves](llaves-de-seguridad.md) caducan a los dos años. Antes de que caduquen, extiéndelas con la clave maestra (`gpg --quick-set-expire HUELLA 2y '*'`) y vuelve a publicar la clave pública.

---

## Cómo leer un error

Cuando algo falla, la respuesta casi siempre está en los registros.

```sh
systemctl --failed
journalctl -b -p err
journalctl -b -1 -p err
sudo dmesg --level=err,warn
```

| Comando | Qué enseña |
|---|---|
| `systemctl --failed` | Los servicios que han fallado en este arranque |
| `journalctl -b -p err` | Todos los errores de este arranque |
| `journalctl -b -1 -p err` | Los del arranque anterior (si el sistema se colgó o no arrancó) |
| `dmesg --level=err,warn` | Los errores y avisos del kernel: hardware, drivers, disco |

Para un servicio concreto:

```sh
systemctl status NOMBRE_SERVICIO
journalctl -u NOMBRE_SERVICIO -b
```

Y para un fallo al compilar, Portage te dice dónde está el registro completo. Mira las **últimas 40 líneas**:

```sh
tail -n 40 /var/log/portage/CATEGORIA:PAQUETE-VERSION:FECHA.log
```

**Cómo buscarlo en internet:** copia la línea concreta del error, sin rutas ni números que sean solo tuyos, y búscala junto con "gentoo". Por eso en el `make.conf` los mensajes de compilación salen en inglés: hay muchísima más información.

Sitios donde preguntar: los [foros de Gentoo](https://forums.gentoo.org/), el [Bugzilla de Gentoo](https://bugs.gentoo.org/) si es un fallo de un paquete, y el canal `#gentoo` en Libera.Chat.

---

## Comprobarlo todo de una vez

Este script revisa todo lo que montamos en la serie y te dice, en verde o en rojo, qué está bien y qué falta. Úsalo después de instalar, después de una actualización gorda o si te has perdido a mitad de la serie.

Guárdalo como `/usr/local/sbin/comprobar-blindado`:

```sh
sudo tee /usr/local/sbin/comprobar-blindado >/dev/null <<'EOF'
#!/bin/bash
# Comprueba el montaje de la serie Gentoo blindado.
[[ $EUID -eq 0 ]] || { echo "Ejecútalo con sudo."; exit 1; }

V=$'\e[32m'; R=$'\e[31m'; A=$'\e[33m'; N=$'\e[0m'
bien() { echo "${V}[ OK ]${N} $1"; }
mal()  { echo "${R}[FALLO]${N} $1"; }
ojo()  { echo "${A}[ AVISO ]${N} $1"; }
prueba() { local t=$1; shift; if "$@" >/dev/null 2>&1; then bien "$t"; else mal "$t"; fi; }

echo "== Arranque"
prueba "Arranque en modo UEFI" test -d /sys/firmware/efi
sb=$(od -An -t u1 /sys/firmware/efi/efivars/SecureBoot-8be4df61-93ca-11d2-aa0d-00e098032b8c 2>/dev/null | awk '{print $NF}')
[[ $sb == 1 ]] && bien "Secure Boot activado" || mal "Secure Boot desactivado"
sm=$(od -An -t u1 /sys/firmware/efi/efivars/SetupMode-8be4df61-93ca-11d2-aa0d-00e098032b8c 2>/dev/null | awk '{print $NF}')
[[ $sm == 0 ]] && bien "Firmware con claves (no en modo setup)" || mal "Firmware en modo setup: faltan las claves"
if command -v sbctl >/dev/null; then
  if sbctl verify 2>/dev/null | grep -q 'is not signed'; then mal "Hay archivos de arranque sin firmar (sbctl verify)"
  else bien "Archivos de arranque firmados (sbctl verify)"; fi
fi
grep -q '\[none\]' /sys/kernel/security/lockdown 2>/dev/null && ojo "Kernel sin lockdown" || bien "Kernel en modo lockdown"
prueba "Menú de arranque sin editor" grep -qx 'editor no' /efi/loader/loader.conf

echo "== Disco"
prueba "TPM 2.0 disponible" test -e /dev/tpmrm0
dev=$(cryptsetup status gentoo_crypt 2>/dev/null | awk '/device:/{print $2}')
if [[ -n $dev ]]; then
  bien "Disco cifrado abierto ($dev)"
  dump=$(cryptsetup luksDump "$dev")
  grep -q 'Version:.*2' <<<"$dump" && bien "LUKS2" || mal "No es LUKS2"
  grep -q 'systemd-tpm2' <<<"$dump" && bien "Desbloqueo por TPM registrado" || ojo "Sin TPM registrado"
  n=$(grep -c 'systemd-fido2' <<<"$dump")
  (( n >= 2 )) && bien "$n llaves FIDO2 registradas" || ojo "$n llave(s) FIDO2: lo recomendable son 2"
  grep -q 'systemd-recovery' <<<"$dump" && bien "Clave de recuperación registrada" || ojo "Sin clave de recuperación"
  grep -q 'Flags:.*allow-discards' <<<"$dump" && bien "TRIM activado en el cifrado" || ojo "TRIM desactivado en el cifrado"
else
  mal "No encuentro el volumen cifrado gentoo_crypt"
fi
for m in / /home /.snapshots /var/log /var/cache; do
  findmnt -no OPTIONS "$m" | grep -q 'subvol=' && bien "$m en su subvolumen" || mal "$m no está en un subvolumen"
done
findmnt -no OPTIONS / | grep -q 'compress=zstd' && bien "Compresión zstd" || ojo "Sin compresión"
prueba "ESP solo para root (umask 0077)" sh -c "findmnt -no OPTIONS /efi | grep -q 'fmask=0077'"

echo "== Usuarios y acceso"
mode=$(grep -E '^HOME_MODE' /etc/login.defs | awk '{print $2}')
[[ $mode == 0700 ]] && bien "Carpetas personales nuevas solo para su dueño" || ojo "HOME_MODE no es 0700"
for h in /home/*/; do
  p=$(stat -c %a "$h")
  [[ $p == 700 ]] && bien "$h solo para su dueño" || ojo "$h tiene permisos $p (mejor 700)"
done
prueba "sudoers correcto" visudo -c
if command -v sshd >/dev/null; then
  cfg=$(sshd -T 2>/dev/null)
  grep -q '^passwordauthentication no' <<<"$cfg" && bien "SSH sin contraseñas" || ojo "SSH acepta contraseñas"
  grep -q '^permitrootlogin no' <<<"$cfg" && bien "SSH sin root" || ojo "SSH permite root"
fi

echo "== Red y sistema"
nft list ruleset 2>/dev/null | grep -q 'policy drop' && bien "Cortafuegos con política drop" || mal "Sin cortafuegos con política drop"
f=$(systemctl --failed --no-legend | wc -l)
(( f == 0 )) && bien "Ningún servicio ha fallado" || mal "$f servicio(s) han fallado (systemctl --failed)"
s=$(btrfs device stats / 2>/dev/null | awk '$2!=0' | wc -l)
(( s == 0 )) && bien "btrfs sin errores de disco" || mal "btrfs tiene errores (btrfs device stats /)"
n=$(ls -1d /.snapshots/antes-* 2>/dev/null | wc -l)
(( n > 0 )) && bien "$n instantánea(s) en /.snapshots" || ojo "Sin instantáneas en /.snapshots"
EOF
sudo chmod 755 /usr/local/sbin/comprobar-blindado
sudo comprobar-blindado
```

Lo que salga en **[FALLO]** está mal o falta; lo que salga en **[ AVISO ]** es mejorable. Cada línea corresponde a un paso de la serie, así que sabes a qué episodio volver.

---

## Glosario

| Término | Qué es |
|---|---|
| **UEFI** | El firmware moderno del PC, el sustituto de la BIOS. Es lo primero que se ejecuta al encender |
| **ESP** | *EFI System Partition*. La partición FAT32 que lee el firmware. Ahí están el cargador y los kernels |
| **Secure Boot** | Función del firmware que solo arranca programas firmados con claves que conoce |
| **PK, KEK, db** | Las tres claves de Secure Boot: la del dueño (PK), la intermedia (KEK) y la que firma lo que arranca (db) |
| **Modo setup** | El firmware sin claves de Secure Boot. Acepta claves nuevas y no comprueba firmas |
| **Option ROM** | Firmware propio de una tarjeta (gráfica, red) que el PC ejecuta al encender. Suele ir firmado por Microsoft |
| **systemd-boot** | El cargador de arranque: el menú que sale al encender |
| **Kernel** | El núcleo del sistema operativo: habla con el hardware |
| **Módulo** | Una pieza del kernel que se carga cuando hace falta, como un driver |
| **initramfs** | Un mini sistema que se carga antes que el de verdad. Aquí, el que abre el disco cifrado |
| **UKI** | *Unified Kernel Image*. El kernel, el initramfs y la línea de arranque en un solo archivo firmado |
| **Línea de arranque** | Las opciones que recibe el kernel al arrancar: qué disco abrir, dónde está la raíz… |
| **TPM** | Un chip (real o emulado) que guarda secretos y mide lo que arranca |
| **PCR** | Los registros del TPM donde se guardan las medidas del arranque. El 7 mide Secure Boot; el 11, el UKI |
| **LUKS2** | El formato de cifrado de disco de Linux |
| **Ranura (keyslot)** | Cada forma de abrir un disco LUKS: una contraseña, una llave, el TPM… Cualquiera lo abre |
| **Cabecera LUKS** | El principio de la partición cifrada, con las ranuras. Sin ella no hay forma de abrir el disco |
| **FIDO2** | El estándar de las llaves de seguridad: passkeys, SSH, sudo, disco |
| **btrfs** | Sistema de archivos con copia al escribir (*copy-on-write*), instantáneas, compresión y checksums |
| **Subvolumen** | Una "carpeta con vida propia" de btrfs: se monta y se fotografía por separado |
| **Instantánea (snapshot)** | Una foto de un subvolumen en un momento dado. Se hace al instante |
| **TRIM** | Avisar al disco de qué zonas están libres |
| **Stage3** | Un Gentoo mínimo ya compilado: el punto de partida de la instalación |
| **chroot** | Entrar en otro sistema como si fuera la raíz, sin arrancarlo |
| **Portage** | El gestor de paquetes de Gentoo. `emerge` es su comando |
| **Ebuild** | La receta que dice cómo descargar, compilar e instalar un paquete |
| **USE** | Opciones que deciden con qué partes opcionales se compila cada programa |
| **Perfil** | El conjunto de valores por defecto de Gentoo para un tipo de sistema |
| **Overlay** | Un repositorio de ebuilds extra, por encima del oficial |
| **GURU** | El overlay de la comunidad de Gentoo |
| **Binhost** | Un servidor de paquetes ya compilados |
| **~amd64** | La rama de pruebas de Gentoo: versiones más nuevas |
| **KVM, QEMU, libvirt** | El motor de virtualización, el emulador del hardware y el gestor de máquinas virtuales |
| **virtio** | Dispositivos virtuales pensados para máquinas virtuales: los más rápidos |
| **virgl** | El 3D de las máquinas virtuales QEMU, traducido a la gráfica del host |
| **pam_u2f** | El módulo que permite usar una llave FIDO2 para sudo y para iniciar sesión |
| **nftables** | El cortafuegos del kernel de Linux |
