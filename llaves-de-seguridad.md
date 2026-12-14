# Llaves de seguridad en Linux: elegirlas y configurarlas enteras

Parte de la serie [Gentoo blindado](guia-gentoo-blindado.md). Aquí está todo lo que hago con una llave de seguridad en Linux: qué es cada función, dónde comprarlas y cómo dejar una **YubiKey 5** configurada entera: FIDO2, SSH, sudo, GPG, códigos TOTP y el disco cifrado.

> **Regla número uno: compra dos llaves** (o más) y registra **siempre las dos** en todo. Una la llevas encima y la otra la guardas en un sitio seguro. Si solo tienes una y se pierde o se rompe, te quedas fuera de todo.

---

## Índice

1. [Qué hace una llave de seguridad](#qué-hace-una-llave-de-seguridad)
2. [Dónde comprarlas](#dónde-comprarlas)
3. [Paquetes necesarios](#paquetes-necesarios)
4. [Primeros pasos con la YubiKey](#primeros-pasos-con-la-yubikey)
5. [FIDO2: el PIN](#fido2-el-pin)
6. [SSH con la llave](#ssh-con-la-llave)
7. [sudo e inicio de sesión con la llave (pam_u2f)](#sudo-e-inicio-de-sesión-con-la-llave-pam_u2f)
8. [GPG (OpenPGP) en la llave](#gpg-openpgp-en-la-llave)
9. [Códigos TOTP (OATH)](#códigos-totp-oath)
10. [El disco cifrado (LUKS)](#el-disco-cifrado-luks)
11. [Webs y servicios (passkeys)](#webs-y-servicios-passkeys)
12. [Pasar la llave a una máquina virtual](#pasar-la-llave-a-una-máquina-virtual)
13. [Resumen: qué tengo en cada llave](#resumen-qué-tengo-en-cada-llave)

---

## Qué hace una llave de seguridad

Una llave de seguridad es un pequeño dispositivo USB (y a veces NFC) con un chip que **guarda claves secretas que nunca salen de él**. El ordenador le pide que firme algo, la llave lo firma dentro, y la clave privada no se puede copiar.

Una YubiKey 5 tiene varias funciones dentro, independientes entre sí:

| Función | Para qué la uso |
|---|---|
| **FIDO2 / U2F** | Entrar en webs sin contraseña (passkeys), SSH, sudo, desbloquear el disco cifrado |
| **OpenPGP** | Mis claves GPG: firmar, cifrar, y también SSH |
| **PIV** (tarjeta inteligente) | Certificados X.509; útil en empresas. Yo no lo uso |
| **OATH** | Códigos TOTP de doble factor (los de 6 cifras), guardados en la llave |
| **OTP** | Escribe un código al tocarla, como si fuera un teclado. Yo lo desactivo |

**¿Por qué es tan segura?** Porque las claves están en el chip y, para usarlas, hace falta **tenerla físicamente**, saber su **PIN** y **tocarla**. Un virus en tu ordenador no puede robar la clave, y una web falsa no puede engañarla: FIDO2 comprueba el dominio.

---

## Dónde comprarlas

Compra **siempre en la tienda oficial o en distribuidores autorizados**. Una llave de un vendedor desconocido podría venir manipulada.

| Marca | Tienda oficial | Qué tiene | Para quién |
|---|---|---|---|
| **Yubico** (Suecia) | [yubico.com/store](https://www.yubico.com/store/) | YubiKey 5: FIDO2, OpenPGP, PIV, OATH y OTP. Security Key: solo FIDO2, más barata | La más usada y la mejor soportada. La que uso yo |
| **Nitrokey** (Alemania) | [shop.nitrokey.com](https://shop.nitrokey.com/shop/category/nitrokeys-7) | Nitrokey 3: FIDO2, OpenPGP, OTP y gestor de contraseñas. Firmware de código abierto | Quien quiera hardware y firmware abiertos |
| **Token2** (Suiza) | [token2.com/shop](https://www.token2.com/shop/category/pin-plus-series) | Serie PIN+: FIDO2 con normas de complejidad del PIN; los modelos nuevos añaden PIV, OpenPGP y TOTP | Buena relación calidad-precio. La que uso en la VM |
| **Google Titan** | [store.google.com](https://store.google.com/product/titan_security_key) | Solo FIDO2, con NFC | Para cuentas de Google y passkeys en general |

Cosas a mirar al comprar:

- **Conector:** USB-A o USB-C, según tus equipos. Con **NFC** también vale para el móvil.
- **¿Solo FIDO2 o todo?** Para webs, SSH y LUKS basta con FIDO2. Para **GPG** necesitas una con **OpenPGP** (YubiKey 5, Nitrokey 3 o las Token2 nuevas).
- **Cuántas passkeys guarda** (claves residentes): las llaves tienen un límite. Mira la ficha.
- Yubico tiene una página para **comprobar que tu llave es auténtica**.

> Los precios cambian; mira la tienda. A finales de 2026, una YubiKey 5 rondaba los 70 € en la tienda española de Yubico, una Nitrokey 3 entre 50 y 60 €, y las Token2 PIN+ entre 20 y 30 €.

---

## Paquetes necesarios

| Para qué | Gentoo | Arch | Debian / Ubuntu |
|---|---|---|---|
| Gestionar la YubiKey (`ykman`) | `app-crypt/yubikey-manager` | `yubikey-manager` | `yubikey-manager` |
| FIDO2 (`fido2-token`) | `dev-libs/libfido2` | `libfido2` | `fido2-tools` |
| Tarjeta inteligente (GPG, PIV) | `sys-apps/pcsc-lite` y `app-crypt/ccid` | `pcsclite` y `ccid` | `pcscd` y `libccid` |
| sudo e inicio de sesión | `sys-auth/pam_u2f` | `pam-u2f` | `libpam-u2f` |
| SSH con FIDO2 | `net-misc/openssh` con la USE `security-key` | `openssh` | `openssh-client` |
| GPG | `app-crypt/gnupg` | `gnupg` | `gnupg` |

En Gentoo:

```sh
echo "net-misc/openssh security-key" | sudo tee /etc/portage/package.use/openssh
sudo emerge -av app-crypt/yubikey-manager dev-libs/libfido2 sys-apps/pcsc-lite app-crypt/ccid \
    sys-auth/pam_u2f net-misc/openssh app-crypt/gnupg
sudo systemctl enable --now pcscd.socket
```

`libfido2` instala las reglas de udev que dejan usar la llave al usuario que tiene la sesión. Desenchufa y vuelve a enchufar la llave después de instalarlo.

---

## Primeros pasos con la YubiKey

```sh
ykman info
```

Muestra el modelo, el número de serie, la versión del firmware y qué funciones están activas por USB y por NFC.

### Desactivar lo que no uses

Si no usas el **OTP**, desactívalo. Si no, al tocar la llave cuando no toca, escribe una ristra de letras (en el campo de la contraseña, en un chat o, peor, en un vídeo que estés grabando):

```sh
ykman config usb --disable OTP
```

Lo mismo con cualquier función que no vayas a usar, por ejemplo `--disable PIV`. Menos funciones activas, menos superficie de ataque. Se pueden volver a activar con `--enable`.

---

## FIDO2: el PIN

Lo primero es ponerle un **PIN a FIDO2**. Sin PIN, cualquiera que coja la llave podría usarla.

```sh
ykman fido info
ykman fido access change-pin
```

- El PIN de FIDO2 puede tener **letras y números**, no solo cifras. Mínimo 4 caracteres; usa más.
- Tras **8 intentos fallidos** se bloquea, y la única salida es **resetear** FIDO2, que borra todas sus claves.
- Para ver las passkeys guardadas: `ykman fido credentials list`.

---

## SSH con la llave

OpenSSH puede guardar la clave en la propia llave FIDO2. Es el tipo `ed25519-sk` (la `sk` es de *security key*).

### Crear la clave

```sh
ssh-keygen -t ed25519-sk -O resident -O verify-required \
    -O application=ssh:personal -C "tu@correo"
```

| Opción | Qué hace |
|---|---|
| `-t ed25519-sk` | Clave Ed25519 dentro de la llave FIDO2 |
| `-O resident` | Se guarda **en la llave**: la puedes recuperar en cualquier ordenador |
| `-O verify-required` | Cada uso pide el **PIN**, además del toque |
| `-O application=ssh:personal` | Un nombre, para tener varias claves SSH en la misma llave |
| `-C` | Un comentario para reconocerla |

Te pedirá el PIN y que toques la llave. Se crean dos archivos en `~/.ssh/`:

- `id_ed25519_sk.pub`: la **pública**, la que copias a los servidores.
- `id_ed25519_sk`: no es la clave privada de verdad, sino un "puntero" a la que está en la llave. Sin la llave no sirve para nada.

### Usarla en un servidor (o en la VM)

```sh
ssh-copy-id -i ~/.ssh/id_ed25519_sk.pub usuario@servidor
ssh usuario@servidor
```

Al entrar, te pedirá el PIN y que toques la llave.

### En otro ordenador

Como la clave es **residente**, la recuperas de la llave:

```sh
cd ~/.ssh
ssh-keygen -K
```

`-K` descarga de la llave los punteros y las claves públicas de todas tus claves residentes.

### La segunda llave

Repite el `ssh-keygen` con la llave de reserva y añade **también** su `.pub` a cada servidor. Así, si pierdes una, sigues entrando con la otra.

### En el servidor: solo con llave

En el servidor, `/etc/ssh/sshd_config.d/10-llave.conf`:

```
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAcceptedAlgorithms sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com
PubkeyAuthOptions touch-required verify-required
```

Con esto, el servidor solo acepta claves de llave física, con toque y con PIN. Antes de recargar `sshd`, comprueba que entras con la llave y deja una sesión abierta por si acaso: `sudo sshd -t && sudo systemctl reload sshd`.

---

## sudo e inicio de sesión con la llave (pam_u2f)

Con **pam_u2f**, la llave sirve para `sudo`, para la pantalla de inicio de sesión, para el bloqueo de pantalla y para casi todo lo que pida contraseña en Linux.

> **Antes de tocar nada de PAM, abre una terminal como root (`sudo -i`) y no la cierres** hasta comprobar que todo funciona. Si te equivocas, PAM te puede dejar sin poder entrar.

### Registrar las llaves

Con la llave principal:

```sh
pamu2fcfg -u "$USER" -o pam://$(hostname) -i pam://$(hostname) -N > /tmp/u2f_keys
```

Con la de reserva, añadiéndola a la misma línea (`-n` quita el nombre de usuario del principio):

```sh
pamu2fcfg -o pam://$(hostname) -i pam://$(hostname) -N -n >> /tmp/u2f_keys
```

Junta todo en una sola línea por usuario y guárdalo en un archivo central, que solo root puede tocar:

```sh
tr -d '\n' < /tmp/u2f_keys | sudo tee /etc/u2f_mappings >/dev/null
echo | sudo tee -a /etc/u2f_mappings >/dev/null
sudo chmod 644 /etc/u2f_mappings
rm /tmp/u2f_keys
```

- `-N`: exige el **PIN** de FIDO2 al usar la llave.
- Ponerlo en `/etc/u2f_mappings`, y no en tu carpeta personal, evita que alguien que entre con tu usuario cambie las llaves registradas.

### sudo con la llave

Edita `/etc/pam.d/sudo` y, **antes** de la primera línea `auth`, añade **una** de estas dos:

```
# Opción A: la llave EN VEZ de la contraseña
auth  sufficient  pam_u2f.so authfile=/etc/u2f_mappings cue pinverification=1 origin=pam://NOMBRE_DEL_EQUIPO appid=pam://NOMBRE_DEL_EQUIPO

# Opción B: la llave ADEMÁS de la contraseña (dos factores)
auth  required    pam_u2f.so authfile=/etc/u2f_mappings cue pinverification=1 origin=pam://NOMBRE_DEL_EQUIPO appid=pam://NOMBRE_DEL_EQUIPO
```

- **`sufficient`**: si la llave valida, no pide la contraseña. Si la llave no está, cae a la contraseña.
- **`required`**: hace falta la contraseña **y** la llave.
- **`cue`**: muestra un aviso para que toques la llave. El mensaje se puede personalizar con `cue_prompt=`.
- **`pinverification=1`**: pide el PIN de la llave.

Pruébalo en **otra terminal**, sin cerrar la de root:

```sh
sudo -k
sudo true
```

Si funciona, haz lo mismo en el archivo de PAM del inicio de sesión (por ejemplo, `/etc/pam.d/sddm` y el del bloqueo de pantalla de KDE, `/etc/pam.d/kde`).

---

## GPG (OpenPGP) en la llave

Las claves GPG sirven para **firmar** (commits de git, correos, paquetes), **cifrar** archivos y correos, y también para **SSH**.

### La forma recomendada: clave maestra fuera, subclaves en la llave

1. Crea la **clave maestra** en el ordenador: solo sirve para certificar. Su copia se guarda **fuera de línea**, en un pendrive cifrado.
2. Crea tres **subclaves**: firma, cifrado y autenticación.
3. Mueve las subclaves a la llave. A partir de ahí, en el ordenador solo quedan "punteros".

```sh
gpg --quick-generate-key "Tu Nombre <tu@correo>" ed25519 cert 2y
gpg --list-keys --keyid-format long
```

Apunta la huella (la línea larga de 40 caracteres) y añade las subclaves:

```sh
gpg --quick-add-key HUELLA ed25519 sign 2y
gpg --quick-add-key HUELLA cv25519 encr 2y
gpg --quick-add-key HUELLA ed25519 auth 2y
```

**Copia de seguridad** antes de moverlas (al pendrive cifrado, nunca a la nube):

```sh
gpg --armor --export-secret-keys HUELLA > /ruta/al/pendrive/maestra.asc
gpg --armor --export HUELLA > /ruta/al/pendrive/publica.asc
gpg --gen-revoke HUELLA > /ruta/al/pendrive/revocacion.asc
```

### Los PIN de OpenPGP

La función OpenPGP tiene su propio **PIN** (de fábrica, `123456`) y un **PIN de administrador** (de fábrica, `12345678`). Cámbialos:

```sh
ykman openpgp access change-pin
ykman openpgp access change-admin-pin
```

### Mover las subclaves a la llave

```sh
gpg --edit-key HUELLA
```

Dentro:

```
key 1
keytocard      (elige 1, Signature key)
key 1
key 2
keytocard      (elige 2, Encryption key)
key 2
key 3
keytocard      (elige 3, Authentication key)
save
```

- `key N` selecciona o deselecciona la subclave número N. Ve de una en una.
- `keytocard` **mueve** la clave: en el ordenador queda un puntero. Por eso la copia de antes.
- Para ponerlas también en la llave de reserva, restaura la copia (`gpg --import maestra.asc`) y repite con la otra llave.

### Exigir el toque

```sh
ykman openpgp keys set-touch sig on
ykman openpgp keys set-touch enc on
ykman openpgp keys set-touch aut on
```

Así, cada firma o descifrado pide **tocar** la llave. Un programa malicioso no podría usarla a tus espaldas.

### Comprobar

```sh
gpg --card-status
gpg --list-secret-keys
```

En `--list-secret-keys`, las subclaves salen como `ssb>`: la `>` indica que están en la llave.

### Firmar los commits de git

```sh
git config --global user.signingkey HUELLA
git config --global commit.gpgsign true
```

---

## Códigos TOTP (OATH)

Los códigos de 6 cifras que piden muchas webs (en vez de una app del móvil) se pueden guardar **en la llave**.

```sh
ykman oath access change
ykman oath accounts add -t "GitHub:tuusuario" SECRETO
ykman oath accounts code
```

- `access change`: pone una **contraseña** a la función OATH. Sin ella, cualquiera con la llave puede ver tus códigos.
- `-t`: exige **tocar** la llave para generar ese código.
- El **SECRETO** es el texto que da la web al activar el doble factor (debajo del código QR).
- En el escritorio puedes usar la app **Yubico Authenticator** en vez de la línea de comandos.

Añade **cada cuenta a las dos llaves**: el secreto solo se ve una vez al activarlo.

---

## El disco cifrado (LUKS)

Con systemd, la llave FIDO2 abre el disco cifrado al arrancar, pidiendo el PIN y el toque:

```sh
sudo systemd-cryptenroll /dev/PARTICION_LUKS --fido2-device=auto \
    --fido2-with-client-pin=yes --fido2-with-user-presence=yes
```

Hazlo con **cada llave**: cada una ocupa su propia ranura en el LUKS. Todo el proceso, junto con el TPM y la clave de recuperación, está en el [Ep. 13 de la guía](guia-gentoo-blindado.md#ep-13-tpm-y-llave-fido2).

---

## Webs y servicios (passkeys)

En las webs que lo admiten (Google, GitHub, Microsoft, Proton, Bitwarden…), en la sección de seguridad de tu cuenta:

- **Llave de seguridad como segundo factor**: contraseña y, además, la llave.
- **Passkey**: entrar **sin contraseña**, solo con la llave, su PIN y el toque.

Registra **siempre las dos llaves** y guarda los códigos de recuperación de cada web en papel.

---

## Pasar la llave a una máquina virtual

Para usar la llave dentro de una VM de QEMU/KVM, mira en el host sus identificadores:

```sh
lsusb
```

Por ejemplo, `1050:0407` es una YubiKey 5. Crea el archivo y conéctala en caliente:

```sh
cat > ~/llave.xml <<'EOF'
<hostdev mode='subsystem' type='usb' managed='yes'>
  <source>
    <vendor id='0x1050'/>
    <product id='0x0407'/>
  </source>
</hostdev>
EOF
virsh -c qemu:///system attach-device NOMBRE_VM ~/llave.xml --live
```

- **Mientras la llave está en la VM, el host no la ve.** Si usas esa llave para sudo en el host, pasa otra a la VM.
- Con una YubiKey (que tiene tarjeta inteligente), suelta antes la parte CCID en el host:
  ```sh
  sudo systemctl mask --runtime --now pcscd.socket pcscd.service
  gpgconf --kill scdaemon
  ```
- Para devolverla: `virsh -c qemu:///system detach-device NOMBRE_VM ~/llave.xml --live` y `sudo systemctl unmask --runtime pcscd.socket pcscd.service`.

Dentro de la VM, comprueba que la ve:

```sh
systemd-cryptenroll --fido2-device=list
```

Y para entrar en la VM por SSH con la llave, desde el host: `ssh-copy-id -i ~/.ssh/id_ed25519_sk.pub usuario@IP_DE_LA_VM`.

---

## Resumen: qué tengo en cada llave

| Función | Llave principal | Llave de reserva |
|---|---|---|
| PIN de FIDO2 | ✓ | ✓ |
| Clave SSH residente (`ed25519-sk`) | ✓ | ✓ (otra clave, también autorizada) |
| sudo e inicio de sesión (pam_u2f) | ✓ | ✓ (en la misma línea de `/etc/u2f_mappings`) |
| Subclaves GPG | ✓ | ✓ (desde la copia de la maestra) |
| Códigos TOTP | ✓ | ✓ (cada cuenta en las dos) |
| LUKS | ✓ | ✓ (cada una en su ranura) |
| Passkeys en webs | ✓ | ✓ |
| OTP | Desactivado | Desactivado |

Y fuera de las llaves, en un **pendrive cifrado** guardado aparte: la clave maestra de GPG, su certificado de revocación, la copia de la cabecera del LUKS y los códigos de recuperación de las webs.

---

## Enlaces

- [Yubico: documentación de ykman](https://docs.yubico.com/software/yubikey/tools/ykman/)
- [Yubico: pam_u2f](https://developers.yubico.com/pam-u2f/)
- [OpenSSH: claves FIDO](https://man.openbsd.org/ssh-keygen#FIDO_AUTHENTICATOR)
- [Wiki de Gentoo: YubiKey](https://wiki.gentoo.org/wiki/YubiKey)
- [drduh: YubiKey Guide](https://github.com/drduh/YubiKey-Guide), la guía más completa sobre GPG con YubiKey
- Manuales: `man ykman`, `man ssh-keygen`, `man pam_u2f`, `man pamu2fcfg`, `man systemd-cryptenroll`
