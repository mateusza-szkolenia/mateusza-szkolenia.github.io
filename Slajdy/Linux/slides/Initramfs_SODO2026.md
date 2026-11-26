<!-- .slide: data-background-image="img/fundacja-sysops-devops-polska-bg-gray.png" -->
<!-- .slide: data-background-size="contain" -->
<!-- .slide: data-autofragments -->

# Initramfs
<!-- .element: style="margin-top: 1em; margin-bottom: 0;" -->
## co się dzieje, zanim wstanie system?
<!-- .element: style="margin-top: 0; font-size: 0.8em;" -->

Mateusz Adamowski
<!-- .element: style="font-size: 0.8em;" -->

SysOps/DevOps MeetUp #89  
Warszawa, 2026-11-26
<!-- .element: style="font-size: 0.8em;" -->

---
<!-- .slide: data-autofragments -->
## O mnie

- sysadmin (od 2005)
- programista
- miłośnik Linuksa (od 2000)
- szkoleniowiec

------
<!-- .slide: data-background="#eee" -->

# initramfs

Komu to potrzebne?

---
<!-- .slide: data-background="#eee" -->
![Tux](img/tux.png) <!-- .element: style="height: 50vh;" -->

---
<!-- .slide: data-background="#000" -->
![Error](img/initramfs/error2.jpg)

---
<!-- .slide: data-background="#000" -->
![Error](img/initramfs/error3.webp)

---
<!-- .slide: data-background="#000" -->
![Error](img/initramfs/error1.jpg)

---
<!-- .slide: data-autofragments -->

## Czy initramfs jest potrzebny?

Często nie

Ale po kolei...

------
<!-- .slide: data-background="#020" -->
<!-- .slide: data-autofragments -->
# Start systemu x86

- UEFI / BIOS
- GRUB
- kernel
- initrd
- systemd
- usługi, GUI

---
<!-- .slide: data-autofragments -->
<!-- .slide: data-background="#888" -->
<!-- .slide: style="font-family: monospace;" -->
## BIOS
<!-- .element: style="color: #fff; background-color: #008;" -->

<div class='cols cols-2'>
<div>

Umie:
* wczytać MBR  
  (446 bajtów)

</div>
<div>

Nie umie:
* tablicy partycji
* systemów plików

</div>

---
<!-- .slide: data-autofragments -->
<!-- .slide: data-background="#000" -->
<!-- .slide: style="font-family: monospace;" -->
## UEFI
<!-- .element: style="color: #ff0; background-color: #004;" -->

<div class='cols cols-2'>
<div>

Umie:
- Tablice partycji  
  (MBR lub GPT)
- FAT

</div>
<div>

Nie umie:
- ext4
- Linux kernel

</div>
</div>

---
<!-- .slide: data-background="#030" -->

BIOS lub UEFI wczytuje bootloader (GRUB)

---
<!-- .slide: data-autofragments -->
<!-- .slide: data-background="#312" -->
<!-- .slide: style="font-family: monospace;" -->
## GRUB
<!-- .element: style="color: #312; background-color: #888;" -->

<div class='cols cols-2'>
<div>

Umie:
- Tablice partycji
- FAT, ext4, XFS, ISO-9660

</div>
<div>

Umie trochę:
- LVM
- RAID
- LUKS

</div>
</div>

---
<!-- .slide: data-background="#030" -->
<!-- .slide: data-autofragments -->

## GRUB

1. wczytuje plik konfiguracyjny
2. ładuje kernel (i initrd)

---
<!-- .slide: data-background="#030" -->
<!-- .slide: data-autofragments -->

## Kernel

1. uruchamia się
2. montuje dysk (`root=`)
3. uruchamia proces `init` (PID 1)

---
<!-- .slide: data-autofragments -->
## Jak dostać się do dysku systemowego?

dostanie się do dysku wymaga modułów

🔃

moduły są na dysku

---
<!-- .slide: data-autofragments -->
<!-- .slide: data-background="#dfd" -->
## initramfs

- minimalistyczne środowisko
- przechowywane na osobnej partycji `/boot`
- ładowane do RAM-u
- sterowniki i podstawowe narzędzia

------
<!-- .slide: data-autofragments -->
<!-- .slide: data-background="#822" -->
## initrd?

---
<!-- .slide: data-background="#ddd" -->
<!-- .slide: data-autofragments -->

## ramdisk vs ramfs

<div class='cols cols-2'>
<div>

ramdisk  
(block device)

</div>
<div>

ramfs
(drzewo katalogów)

</div>

---
<!-- .slide: data-autofragments -->
<!-- .slide: data-background="#822" -->
## struktura initrd

- urządzenie blokowe
- ext2
- (kernele przed 2.6)

---
<!-- .slide: data-autofragments -->
<!-- .slide: data-background="#822" -->
## initrd

- łatwe ładowanie
- trudniejsze budowanie

------
<!-- .slide: data-autofragments -->
<!-- .slide: data-background="#282" -->
# struktura initramfs
<!-- .element style="font-size: 2em" -->

- archiwum `cpio`
- (od kernela 2.6)

---
<!-- .slide: data-autofragments -->
<!-- .slide: data-background="#fa2" -->
# cpio?

- poprzednik tara

---
<!-- .slide: data-autofragments -->
<!-- .slide: data-background="#282" -->
# initramfs

- łatwiejsze budowanie

------
![ls](img/initramfs/ls1.png)

---
## skrypt `init`

<iframe src='assets/initramfs-init.html' style='width: 60vw; height: 40vh;'></iframe>

---
### `/bin/init` TL;DR

```sh
# ...
# przygotuj /newroot
# ...

exec run-init /newroot /bin/init "$@"
```

------
<!-- .slide: data-autofragments -->
# Busybox

- lekka implementacja coreutils
- util-linux
- ip
- ... i nie tylko

------
<!-- .slide: data-autofragments -->
# Narzędzia

- `lsinitramfs`
- `unmkinitramfs`

------
<!-- .slide: data-autofragments -->
<!-- .slide: data-background="#000" -->
# cryptroot

`Please unlock disk sda2_crypt: ...`
<!-- .element: style="color: #3f3; text-shadow: #000 1px 1px 1px;" -->

Szyfrowany dysk wymaga hasła...

... wpisanego lokalnie

---
<!-- .slide: data-autofragments -->
Use case #1:

# zdalne wprowadzanie hasła

- jak podać hasło zdalnie?

---
<!-- .slide: data-autofragments -->
<!-- .slide: data-background="#822" -->

# KVM / IPMI / BMC

- powolne, niewygodne
- nieustandaryzowane  
  (producenci sprzętu i prowiderzy)
- trudne w automatyzacji

---
<!-- .slide: data-autofragments -->
<!-- .slide: data-background="#131" -->
## zdalny dostęp do initramfs

- sieć  
  (DHCP lub statyczny IP)
- serwer SSH
- ...VPN?

---
<!-- .slide: data-autofragments -->
<!-- .slide: data-background="#321" -->
## dropbear

- mały serwer SSH
- gotowa integracja w Debianie:  
  `apt install dropbear-initramfs`
- (trzeba wrzucić klucze SSH)

---
![dropbear](img/initramfs/dropbear1.png)

---
![dropbear](img/initramfs/dropbear2.png)

---
<!-- .slide: data-autofragments -->
## dropbear

- uwierzytelnianie tylko na klucze
- warto używać innego portu
- podawanie hasła można zautomatyzować

------
<!-- .slide: data-autofragments -->
<!-- .slide: data-background="#513" -->

# initramfs w Debianie
<!-- .element: style="font-size: 2em;" -->

- `update-initramfs`
- `/usr/share/initramfs-tools`
- `/etc/initramfs-tools`

---
<!-- .slide: data-autofragments -->
## Rozbudowywanie initramfs

- trzy rodzaje plików:
  - ustawienia
  - hooki
  - skrypty
- konfiguracja: `/etc/initramfs-tools`
- przebudowa obrazu: `update-initramfs -u`

---
<!-- .slide: data-autofragments -->
## conf.d

- pliki konfiguracyjne
- zmienne środowiskowe
- ładowane automatycznie  
  (warto dodać `export`)

---
## przykład

```
WLAN_SSID=Moja_siec
WLAN_PASS=tajn3hasl0

export WLAN_SSID WLAN_PASS
```

---
<!-- .slide: data-autofragments -->
## hooks

- uruchamiane podczas budowania
- kopiują do obrazu potrzebne pliki  
  (programy, biblioteki, moduły, konfiguracje)

---
## przykładowy hook

```sh
#!/bin/sh

[ "$1" = "prereqs" ] && exit 0

. /usr/share/initramfs-tools/hook-functions

copy_exec /usr/bin/wg
copy_exec /bin/busybox /bin/busybox.full
```

---
<!-- .slide: data-autofragments -->
## `hook-functions`

- `copy_exec`: wgraj program (wraz z bibliotekami)
- `copy_file`: wgraj dowolny plik
- ...

---
<!-- .slide: data-autofragments -->
# skrypty

- uruchamiane przez `init` w `initramfs`
- kilka etapów do wyboru

---

```
    init-top
        ↓               [ładowanie modułów]
    init-premount
            ↓
        local-top
            ↓
        local-premount
            ↓            [montowanie /]
        local-bottom
            ↓
    init-bottom
        ↓                [start systemu]
```
---

# szablon skryptu

```sh
#!/bin/sh

PREREQ="udev"

prereqs() {
    echo "$PREREQ"
}

case "$1" in
    prereqs)
        prereqs
        exit 0
    ;;
esac
```

---

# szablon skryptu (oneliner)

```sh
#!/bin/sh

test "$1" = "prereqs" && echo "udev" && exit 0
```

---
<!-- .slide: data-background="#131" -->
# Uwaga

Krok służy ustaleniu zależności (kolejności) uruchamiania skryptów.

---
<!-- .slide: data-background="#822" -->
# Uwaga

Skrypt jest uruchamiany również w trakcie budowania `initramfs` (na hoście).

Parametr: `prereqs`

------
<!-- .slide: data-autofragments -->
Use case #2

# wireguard

---
## hook

```sh
...

copy_exec /usr/bin/wg

manual_add_modules wireguard

copy_file conffile /etc/initramfs/wg0.conf /conf/wg0.conf
```

---
<!-- .slide: data-autofragments -->
<!-- .slide: data-background="#411" -->
## wg

- nie korzystamy z `wg-quick`
- część kroków robimy *ręcznie*

---
## skrypt (init-premount)

```sh
...

ip link add "$interface" type wireguard
ip link set "$interface" up
wg setconf "$interface" /conf/wg0.conf

ip address add "$addr" dev "$interface"
ip route add "$route" dev "$interface"
```

---
![wg](img/initramfs/wg1.png)

------
<!-- .slide: data-autofragments -->
Use case #3

## wifi

---
## hook

```sh
...

copy_file conffile /etc/initramfs-tools/wpa_supplicant.conf \
            /conf/wpa_supplicant.conf

copy_exec /usr/sbin/iw
copy_exec /usr/sbin/wpa_supplicant
copy_exec /usr/sbin/wpa_cli

manual_add_modules mwifiex_sdio
```

---
## skrypt (init-premount)

```sh
...

modprobe "$WLAN_MODULE"
sleep 5

for TTT in 4 8 16 32; do
    wpa_supplicant -B -i wlan0 -c /conf/wpa_supplicant.conf
    ipconfig -t "$TTT" -d wlan0 && exit 0
    wpa_cli -p /run/wpa_supplicant -i wlan0 terminate
    echo "Wifi retrying"
    sleep "$TTT"
done
```

------
<!-- .slide: data-autofragments -->

Use case #4

## notyfikacje

- `curl` / `wget` mogą wysłać informację o postępie startu
- np. błąd montowania rootfs albo gotowość do odblokowania LUKS
- sieć i DNS muszą działać
- ...oraz certyfikaty CA jeśli chcemy HTTPS

---
<!-- .slide: data-background="#fff" -->

## ntfy.sh

![ntfy](img/ntfy.jpg)

---

## conf.d/ntfy

```
NTFYSH_HOSTNAME="mojserwer01"
NTFYSH_TOPIC="mati_homelab"

export NTFYSH_HOSTNAME
export NTFYSH_TOPIC
```

---

## skrypt (init-premount)

```sh
(
  attempts=10
  while [ "$attempts" -gt 0 ]; do
    wget -q -T 5 -O /dev/null \
      --no-check-certificate \
      --post-data="$(uname -r)" \
      --header="Title: ${NTFYSH_HOSTNAME}: dropbear ready" \
      --header='Tags: teddy_bear' \
      "https://ntfy.sh/${NTFYSH_TOPIC}" && break

    attempts=$((attempts - 1))
    [ "$attempts" -gt 0 ] && sleep 5
  done
) &
```

---

![ntfy](img/initramfs/ntfy1.png) <!-- .element: style="width: 70%" -->

------
<!-- .slide: data-autofragments -->
# Więcej pomysłów

- ntp
- iptables
- bootsplash (plymouth)

------

# Initramfs from scratch

---
<!-- .slide: data-autofragments -->
# Budowa własnego initramfs od zera

- `busybox` jako /bin/sh
- trywialny `init`
- spakowanie `cpio`

---

## trywialny init

```
#!/bin/sh

echo "Welcome to myinitramfs!"
sh
```

---
## budowa initramfs

```sh [1-2|3-4|5|6]
mkdir -p initramfs && cd initramfs
mkdir -p bin
cp "$SRC/busybox" bin/busybox
cp "$SRC/init" bin/init
ln -s busybox bin/sh
find . | cpio --owner=0:0 -H newc -o > ../initrd
```
---

![ntfy](img/initramfs/scratch1.png)

------
<!-- .slide: data-autofragments -->
# Diskless?

A gdyby tak nie montować dysku i zostać w RAM-ie na zawsze?

---
<!-- .slide: data-autofragments -->
# Diskless
## (aka LiveCD)

- docelowy `rootfs` spakowany wewnątrz initramfs

---
<!-- .slide: data-autofragments -->
## rootfs

Budujemy za pomocą:
- `debootstrap` (lub `mmdebstrap`)
- `dnf --installroot...`
- `apk --root`
- `mkosi`

---
<!-- .slide: data-autofragments -->
## poprawki rootfs

- wyczyszczenie /etc/machine-id
- wyczyszczenie kluczy *sshd*
- wgranie `authorized_keys`

---
<!-- .slide: data-autofragments -->
## optymalizacje rootfs

- usunięcie cache APT
- kompresja list APT

---
<!-- .slide data-autofragments -->
## optymalizacje kernela

Usunięcie obsługi:

- wifi?
- dźwięk?
- ...

---
## przejście do nowego systemu

```sh
memsize=1000000
mkdir -p /newroot
mount -t tmpfs -o "size=${memsize}k,mode=0755" tmpfs /newroot

tar -x -C /newroot --strip-components=1 < /rootfs.tar

exec /bin/run-init /newroot /sbin/init "$@"
```

---
## memsize?

Można wykryć:

```sh
mount -t proc proc /proc
memsize="$(sed -ne '/^MemTotal/s/^.*: *\(.*\) kB$/\1/p' /proc/meminfo)"
umount /proc
```

---
## A może squashfs?

```sh
mkdir -p /rootfs-ro
mount -t squashfs -o loop,ro /rootfs.squashfs /rootfs-ro

mkdir -p /overlay
mount -t tmpfs -o "size=${memsize}k,mode=0755" tmpfs /overlay

mkdir -p /overlay/upper /overlay/work /newroot
mount -t overlay overlay -o \
  lowerdir=/rootfs-ro,upperdir=/overlay/upper,workdir=/overlay/work \
  /newroot

exec /bin/run-init /newroot /sbin/init "$@"
```

---
<!-- .slide: data-autofragments -->
# Co dalej?

- PXE lub iPXE?
- zastosowania:
  - systemy ratunkowe
  - bezstanowe serwery usług (*stateless*)
  - fizyczne serwery z **golden image**

---
<!-- .slide: data-autofragments -->
## Zalety Golden Image

- bezpieczeństwo
  - utrudnione *persistence* (trwałość)
  - aktualizacje przez reboot
- mniejszy *configuration drift*

------
<!-- .slide: data-autofragments -->
# dracut

- generator initramfs używany m.in. w Fedorze i RHEL
- moduły dobierają potrzebne funkcje: LVM, LUKS, RAID, sieć
- obraz dopasowany do hosta albo ogólny
- budowanie: `dracut -f`
- zawartość obrazu: `lsinitrd`

------
<!-- .slide: data-autofragments -->
# systemd w initramfs

- `systemd` może być PID 1 w initramfs
- zamiast skryptów - jednostki systemd
- po przygotowaniu systemu następuje przejście do właściwego rootfs
- Ubuntu 26.04

------
<!-- .slide: data-autofragments -->
# UKI

Unified Kernel Image

- jeden plik EFI może zawierać cały obraz startowy
- UKI łączy kernel, initramfs i wiersz poleceń kernela
- *ukify* - narzędzie projektu systemd
- można go podpisać do uruchamiania z Secure Boot

---
# ukify

```sh
ukify build \
    --linux=kernel-x.y.z" \
    --initrd=initrd-x.y.z.gz" \
    --cmdline="console=tty0" \
    --output="mojsystem.efi"
```

---
# kexec

```sh
kexec -l inny-kernel \
        --append=...cmdline... \
        --initrd=inny-initrd
```
------
<!-- .slide: data-background-image="img/fundacja-sysops-devops-polska-bg-gray.png" -->
<!-- .slide: data-background-size="contain" -->
# Szkolenia

<ul id='lista-szkolen'>
<li class=fragment>
<a href="https://www.sysopspolska.pl/szkolenia/python/"><b>Python dla administratorów</b></a><br>
</li>
<li class=fragment>
<a href="https://www.sysopspolska.pl/szkolenia/git/"><b>Git</b></a><br>
</li>
</ul>

<p class=fragment><code>https://www.sysopspolska.pl/szkolenia</code></p>

<style>
#lista-szkolen {
    display: flex;
    list-style: none;
    text-align: center;
}
#lista-szkolen li {
    width: 45%;
}
</style>

------
<!-- .slide: data-autofragments -->
# Materiały

- materiały i pozostałe slajdy:

[mateusza-szkolenia.github.io](https://mateusza-szkolenia.github.io/)

------

[Koniec](./)
