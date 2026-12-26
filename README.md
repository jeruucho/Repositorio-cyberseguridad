# Mi primer laboratorio de ciberseguridad

Acá está todo lo que hice para armar mi máquina de prácticas: una VM con Ubuntu en VirtualBox.

## 1. Red en NAT

![Red en modo NAT](Capturas/1Nat.png)

Antes de prender la VM por primera vez puse la red en NAT. Así la VM puede usar internet a través de mi compu, pero nadie de mi red la puede ver ni conectarse a ella. Si algo sale mal adentro de la VM, queda ahí y no afecta a mi compu ni al resto del Wi-Fi.

## 2. Instalación de Ubuntu

![Instalación de Ubuntu](Capturas/8Instalacion.png)

Instalé Ubuntu 26.04.1 LTS en la VM desde la ISO. En la captura se ve el instalador copiando los archivos al disco virtual.

## 3. Windows: usuario y actualizaciones

![Usuario estándar en Windows](Capturas/6Usuarios%20windows.png)

Me creé un usuario estándar (`practicas`) aparte de mi cuenta de administrador. Si practicando ejecuto algo raro, no va a poder tocar el sistema.

![Windows Update](Capturas/7Windows%20update.png)

Actualicé Windows hasta que quedó al día. Las actualizaciones arreglan fallas de seguridad que ya se conocen.

## 4. Linux: actualizaciones, usuarios y permisos

![Sistema actualizado](Capturas/2Sistema%20actualizado%20al%20dia.png)

Actualicé Ubuntu con `sudo apt update` y `sudo apt upgrade`, por lo mismo que en Windows.

![Usuarios](Capturas/3Usuarios.png)

Creé el usuario `practicas` sin permisos de administrador (no está en el grupo `sudo`, mientras que `vboxuser` sí). La idea es no andar siempre como admin.

![Permisos](Capturas/4Permisos.png)

Creé un archivo y con `ls -l` vi sus permisos, o sea, quién lo puede leer, modificar o ejecutar.

## 5. Snapshot

![Snapshot](Capturas/5Snapshot.png)

Con la VM apagada saqué una instantánea llamada "Hardening Inicial". Es como un punto de guardado: si después rompo algo, vuelvo a como estaba acá.
