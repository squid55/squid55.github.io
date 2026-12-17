---
title: "Board farm setup"
description: "A plan to put four boards in a 10-inch rack and tie them together with PoE and labgrid"
date: 2026-12-11
cover: "img/02-slide-deployment-way.jpg"
tags: [board-farm, labgrid, poe, ci, raspberry-pi-5, jetson, risc-v]
target: "Raspberry Pi 5, Jetson Orin Nano, Radxa QCS6490, SiFive RISC-V"
toc: true
---

## What a board farm is

A board farm is a setup that gathers several development boards in one place so that
power can be switched on and off, the serial console read, and a new image loaded and
booted, all without anyone touching the boards. Attached to CI, it lets every commit be
tested on real hardware.

Handling one board automatically takes three things.

| What is needed | How my setup does it |
|---|---|
| Power control | Per-port power control on a managed PoE+ switch |
| Console | A USB-UART adapter connects the board's UART to the host |
| Image deployment | Network boot (TFTP/NFS) |

The flow is as follows. Build the kernel, put it in the TFTP folder, cycle power on the
PoE port, drive the bootloader over serial to make it boot from the network, run the
tests and collect the logs, then cut the power.

## The talk I used as a reference

The talk I used while making this plan is Francesco Cervigni's (Neoncomputing)
[Demystifying Board Farms: Build a Mini Desktop Board Farm With Standard Tools and Hardware](https://osselceu2026.sched.com/event/2RaYr/demystifying-board-farms-build-a-mini-desktop-board-farm-with-standard-tools-and-hardware-francesco-cervigni-neoncomputing).
It was given at OSS + ELC Europe 2026 on October 7, 2026, and the video is on
[YouTube](https://youtu.be/q8orBsK0fwk).

I wrote the summary below from the abstract and the 48 pages of
[slides](https://hosted-files.sched.co/osselceu2026/a8/ELCE_2026_10_07_Cervigni_Neoncoputing_Board_Farms.pdf)
attached to the session page. I have not watched the video to the end.

The talk demonstrates two mini board farms, one based on LAVA and one based on labgrid.
Both use GitLab CI/CD and a 10-inch rack.

The main point is to approach a board farm as deployment, not development. Do not build
your own tools; use off-the-shelf hardware and standard frameworks, and put the buying
list and the configuration at the center.

- Unify all network, USB and serial I/O on keystone patch panels.
- Use PoE aggressively for power, and calculate the switch's power budget.
- Avoid Dupont connectors and use ferrules and block terminals.
- On the operations side, it lists install automation, a VPN such as Tailscale, and periodic surveys (DORA metrics).

It says a 10-inch rack is limited to one board per shelf, because the parts needed for
automation have to go on the shelf too.

![A Raspberry Pi 3 on a 10-inch shelf](img/01-slide-tray-size.jpg "Size comparison of a 10-inch shelf and an RPi 3. Source: Francesco Cervigni, Demystifying Board Farms, OSS + ELC Europe 2026")

A keystone frame goes at the back of the shelf, and the shelf connects to other shelves
only through that frame. Every port gets a name, and signals other than USB (serial,
modbus and so on) are brought out on RJ45 where possible.

![A shelf with a keystone frame at the back](img/02-slide-deployment-way.jpg "Keystone and managed PoE at the back of the shelf, LEDs and buttons at the front. Source: Francesco Cervigni, Demystifying Board Farms, OSS + ELC Europe 2026")

Among the slides, the hardware-side "Development vs. Deployment" table is as follows.

| Development | Deployment |
|---|---|
| Custom front panel connectors (DIY) | Trays and keystone board |
| /dev/ttyUSB0 | Find specialized *→ ETH hw and move to addresses (IP, other protocols) |
| Any DIY | Buying list + configuration |
| Dupont connectors | Ferrule and block terminal |

![The Development vs. Deployment table](img/03-slide-dev-vs-deploy.jpg "Source: Francesco Cervigni, Demystifying Board Farms, OSS + ELC Europe 2026")

A similar resource is
[Board Farms for Everyone](https://static.sched.com/hosted_files/osseu2022/73/OSSEU22%20-%20Board%20Farms%20for%20Everyone.pdf)
from OSS EU 2022.

## Terms

| Term | Meaning |
|---|---|
| Keystone jack | A small connector module that snaps into a standard frame. RJ45, USB, HDMI and screw terminal types fit the same opening |
| Keystone patch panel | A blank panel with only keystone openings. The ones for 10-inch racks usually have 12 ports |
| Panel connector | A feed-through connector fixed with screws into a hole cut in a panel |
| Dupont connector | Jumper wire for 2.54mm pin headers. It has no lock, so it does not suit always-on operation |
| Ferrule | A metal sleeve crimped onto the end of stranded wire. It makes a screw terminal grip the wire firmly |
| Block terminal | A terminal strip that clamps wires with screws. The pluggable kind can be pulled out and put back as a whole |
| PoE splitter | An adapter that splits a PoE cable into a data RJ45 and a power output |
| labgrid, LAVA | Frameworks that abstract a board's power, console and boot to automate testing |

![Several kinds of keystone modules](img/04-slide-keystone.jpg "Keystone modules. Source: Francesco Cervigni, Demystifying Board Farms, OSS + ELC Europe 2026")

![Ferrules and a crimping tool](img/05-ferrules.jpg "Ferrules and a crimping tool. The ones at the top have insulating sleeves. Photo: Simon A. Eugster, CC BY-SA 3.0, Wikimedia Commons")

## The equipment I have

| Category | Equipment | Notes |
|---|---|---|
| Device under test | Raspberry Pi 5 + Hailo AI HAT (Hailo-8L) | Officially supports network boot |
| Device under test | Jetson Orin Nano | Flashing needs the recovery pin and USB |
| Device under test | Radxa's Qualcomm board (QCS6490 family) | Bootloader recovery is through EDL mode |
| Device under test | SiFive RISC-V board | I expect U-Boot TFTP boot |
| Mounting | 10-inch 8U rack (DeskPi RackMate T1) | Usable shelf size about 212 × 200mm, 1U is 44.45mm |
| Development PC | ThinkPad X13 (Ubuntu) | Ghostty + tmux |

I have not yet confirmed the exact model names of the Radxa board and the SiFive board.

<!-- Photo: the four boards laid side by side -->
<!-- Photo: the empty rack -->

## Layout

```
Control host (mini PC: labgrid, TFTP/NFS, CI runner, Tailscale)
   ├── Managed PoE+ switch ── RJ45 ──> each board (network + power)
   └── Powered USB hub ── USB-UART adapter ×4 ── terminal wiring ──> each board's UART
```

I have settled five things.

1. Mounting is a 10-inch rack.
2. Power and network ride on a single RJ45 through PoE. Boards are power-cycled with the
   per-port power control of a managed PoE+ switch. At first I considered a USB relay,
   then dropped it.
3. Serial is wired with screw block terminals and ferrules instead of Dupont jumper
   wires. On the host I use `/dev/serial/by-id/...` or a name pinned with udev instead of
   `/dev/ttyUSB0`.
4. For software I use labgrid first. It is light and based on pytest. I will look at LAVA
   when KernelCI integration becomes necessary.
5. I complete power, console and network boot with one RPi5, then expand in the order
   SiFive, Jetson, Radxa.

<!-- Photo: an image of the expected layout made with Nano Banana. The caption states that it is a generated image -->

From here on are the values I will keep next to me during assembly. All of them are
values I read in manufacturer documents, and none has been checked on real hardware.
Where the documents disagree with each other, I wrote that they disagree.

## Rack

These are the [RackMate T1](https://wiki.deskpi.com/rackmate/rackmate-t1) specifications from the DeskPi wiki.

| Item | Value |
|---|---|
| Outer dimensions | 281 × 200 × 451mm (width × depth × height) |
| Height | 8U. 1U is 44.45mm, so 8U is 355.6mm |
| Rack screws | #10-32, 5/16 inch long |
| 1U shelf (DP-0031) | Overall width 250mm, inner width 212mm, depth 200mm, height 43mm |

Equipment that goes on a shelf can be up to 212mm wide and 200mm deep. When choosing a
switch, this size is the first constraint.

Of the accessories DeskPi sells separately, the ones useful for a board farm are as follows.

| Model | Item |
|---|---|
| DP-0031 | 1U shelf |
| DP-0033 | 1U SBC shelf. Base 216 × 100mm |
| DP-0060 | 12-port blank keystone panel |
| DP-0034 | 12-port CAT6 patch panel |
| DP-0044 | D-ring cable management panel |
| DR-0007 | 1U panel with four 40mm fans |

The DP-0042 is named a PDU, but it is a device that distributes DC through a toggle
switch per channel. It has no remote control, so it cannot be used for power automation.

{{< note todo >}}
I could not find an official list of how many shelves come in the box. I have to count them on the rack I have.
{{< /note >}}

The slot assignment is still tentative.

| Position | Height | What goes there |
|---|---|---|
| Top | 1U | PoE switch |
| | 2U | Jetson Orin Nano |
| | 2U | RPi5 + HAT |
| | 1U | Radxa |
| | 1U | SiFive |
| Bottom | 1U | Mini PC, USB hub |

The Jetson developer kit, including heatsink, fan and feet, is 103 × 90.5mm and 34.77mm high
([carrier board specification](https://developer.nvidia.com/downloads/assets/embedded/secure/jetson/orin_nano/docs/jetson_orin_nano_devkit_carrier_board_specification_sp.pdf), chapter 4).
It fits within the inner height of 1U, but leaves almost no gap for wiring above it.

## PoE

### Standards

These values come from the
[Ethernet Alliance overview of 802.3bt](https://ethernetalliance.org/wp-content/uploads/2019/12/WP_EA_Overview8023bt_V2p1_FINAL.pdf).

| Standard | Power the switch puts out at the port | Power the device receives |
|---|---|---|
| 802.3af (PoE) | 15.4W | 13W |
| 802.3at (PoE+) | 30W | 25.5W |
| 802.3bt Type 3 | 60W | 51W |
| 802.3bt Type 4 | 90W | 71.3W |

On a "30W per port" switch, what a board can actually use is 25.5W. The conversion loss
of a HAT or splitter comes out of that as well.

With standard PoE, the switch applies voltage only after it has checked the device's
signature resistance (25kΩ). Passive PoE always has voltage applied without any check, so
it can destroy a device that does not know about PoE
([Ethernet Alliance](https://ethernetalliance.org/blog/2018/02/06/the-hazards-of-passive-poe/)).
If the plan is to bring serial out on RJ45, a PoE cable must never get plugged into that port.

### Power calculation

| Board | Documented value | Source |
|---|---|---|
| RPi5 | About 12W maximum | Raspberry Pi 5 launch post |
| Hailo-8L M.2 module | Typically 1.4 to 1.9W, 6.6W maximum | Hailo datasheet |
| Jetson Orin Nano | Module power modes 7W, 15W, 25W (Super) | NVIDIA blog |
| Radxa Dragon Q6A | 18W minimum, 24W or more recommended when using USB 3.1 and PCIe | Product brief |

The RPi5 and the Hailo-8L at their maximums add up to 18.6W, which is within 25.5W. The
Jetson in 25W mode plus peripherals can exceed 25.5W. The NVIDIA forum says to measure
with `tegrastats` first. Left in 15W mode, it has headroom.

Adding the three boards at their maximums gives 18.6 + 25.5 + 24 = 68.1W. The switch's
total PoE budget has to be larger than this. I left the SiFive out on the assumption that
it does not use PoE.

## Choosing a switch

There are three criteria: a size that fits on the shelf (212mm wide or less), the total
PoE budget, and whether port power can be switched on and off from a script.

The third depends on what labgrid supports. Looking at `labgrid/driver/power/` in the
labgrid source ([b15a677](https://github.com/labgrid-project/labgrid), 2026-12-11), there
are two backends for PoE switches.

| Backend | Method | Notes |
|---|---|---|
| `poe_mib` | Writes `pethPsePortAdminEnable` of the standard PoE MIB (RFC 3621) over SNMP. The OID is `1.3.6.1.2.1.105.1.1.1.3.1.<port>` | It says it was tested on a Cisco CBS350. The community is hardcoded to `private` |
| `poe_netgear_plus` | Calls the web interface of Netgear Plus switches over HTTP | Supported models follow the py-netgear-plus list |

For smart plugs there are the `tapo` (TP-Link Tapo), `shelly_gen1`, `shelly_gen2` and
`tplink` backends. When running the SiFive from a smart plug, I can pick from these.

I looked for candidates of the right width, and none met all three criteria.

| Model | Size (mm) | PoE | Script control |
|---|---|---|---|
| MikroTik CRS112-8P-4S-IN | 200 × 142 × 44 | 8 ports, 450mA per port, 1.4A total | `poe-out=off` and `power-cycle` from the CLI. For SNMP, only reads are documented |
| TP-Link SG2210P (v5) | 209 × 126 × 26 | 8 ports, 61W total | CLI, SNMP. I have not verified support for the standard PoE MIB |
| Ubiquiti USW-Ultra-210W | 203 × 76 × 33 | 7 ports, 202W total | The official documentation has only the UniFi controller |
| Netgear GS308EPP | 158 × 101 × 27 | 8 ports, 123W total | Web UI. I have not verified whether it is on the `poe_netgear_plus` support list |

- The CRS112 gives about 22 to 26W per port (450mA × 48 to 57V). The stock adapter is 28V,
  so getting 802.3af/at output requires buying a separate 48 to 57V supply. The
  `forced-on` setting behaves like passive PoE, so I will not use it.
- The SG2210P totals 61W, which falls short of the 68.1W calculated above.
- I left out the Zyxel GS1900-8HP and the Netgear GS110TPP because they are 236 to 250mm wide.

{{< note todo >}}
Whether `poe_mib` actually switches ports on and off has to be checked with the commands
below once I have the switch. I could not find out before buying.
{{< /note >}}

```bash
# Turn off PoE on port 3 (2 = off, 1 = on)
snmpset -v2c -c private <switch IP> 1.3.6.1.2.1.105.1.1.1.3.1.3 i 2
snmpget -v2c -c private <switch IP> 1.3.6.1.2.1.105.1.1.1.3.1.3
```

If the switch does not work with `poe_mib`, I have to fall back to labgrid's `rest` or
`simplerest` backend, or to an `ExternalPowerDriver` wrapping the CLI. That departs from
the "configuration only" the talk describes.

## Wiring per board

There are three wires between a USB-UART adapter and a board. The adapter's TX goes to
the board's RX, the adapter's RX to the board's TX, and GND to GND. The adapter's VCC is
left unconnected.

### Raspberry Pi 5

![Raspberry Pi 5](img/06-rpi5.jpg "Raspberry Pi 5. Photo: SimonWaldherr, CC BY 4.0, Wikimedia Commons")

| Item | Value |
|---|---|
| Console | The 3-pin debug connector labeled `UART` on the board. JST-SH 1.0mm |
| Pins | Pin 1 RX (into the board), pin 2 GND, pin 3 TX (out of the board) |
| Voltage, speed | 3.3V, 115200 8N1 |
| Linux device | `/dev/ttyAMA10`. `/dev/serial0` points to it |
| Power | 5V 5A (USB-C). PoE is supported at 802.3at, but needs a separate HAT |

The sources are the [debug connector specification](https://datasheets.raspberrypi.com/debug/debug-connector-specification.pdf) and the
[UART configuration documentation](https://www.raspberrypi.com/documentation/computers/configuration.html#primary-and-secondary-uart).

The debug connector is enabled without any configuration. To get the Linux console as
well, `cmdline.txt` must contain `console=serial0,115200`. Bringing it out to a block
terminal needs one JST-SH 3-pin cable.

Another way is to take the console from GPIO 14/15 (pins 8 and 10) on the 40-pin header.
With `enable_uart=1` in `config.txt`, the console comes out here when no cable is on the
debug connector. A HAT covers the 40-pin header, so the debug connector is the better
choice.

The PoE HAT has two problems.

First, the official PoE+ HAT is for the Pi 3B+ and Pi 4. On the Pi 5 the PoE pins moved
next to the Ethernet jack, so it does not fit. For the Pi 5 there are Waveshare's PoE HAT
(F), (G) and (H). All are 802.3af/at and supply 5V at 4.5 to 5A. These HATs feed 5V
through the GPIO header, so the Pi treats the supply as a 3A one. The Waveshare wiki says
to put `PSU_MAX_CURRENT=5000` in the EEPROM configuration.

Second, I could not find a case where a PoE HAT and the Hailo HAT were stacked together
and worked. The official documentation has no description of using the two together. On
the [Raspberry Pi forum](https://forums.raspberrypi.com/viewtopic.php?t=383524) there are
two posts saying that an AI HAT+ stacked on a Waveshare PoE HAT did not show up in
`lspci`. The only method reported as working in the same thread is moving the Hailo M.2
card from the AI Kit onto a Waveshare PoE M.2 HAT+.

{{< note todo >}}
I have to check whether my Hailo is the kind whose M.2 card can be removed. If it cannot,
I have to consider running the RPi5 from USB-C power and a smart plug instead of PoE.
{{< /note >}}

### Jetson Orin Nano

The sources are the [carrier board specification SP-11324-001 v1.3](https://developer.nvidia.com/downloads/assets/embedded/secure/jetson/orin_nano/docs/jetson_orin_nano_devkit_carrier_board_specification_sp.pdf) and the
[user guide](https://docs.nvidia.com/jetson/orin-nano-devkit/user-guide/latest/howto.html).

| Item | Value |
|---|---|
| Power jack | Barrel 5.5 × 2.5mm, center positive. 9 to 20V, 3.5A maximum. The stock adapter is 19V |
| Console | Pins 3 and 4 of the 12-pin button header (J14). GND is on pins 7, 9 and 11 |
| Voltage, speed | 3.3V, 115200 |
| Linux device | `ttyTCU0` |
| Auto power-on | Default. It boots as soon as power is applied |
| Recovery mode | Apply power with J14 pin 9 (GND) and pin 10 (FC REC) shorted |
| Reset | Briefly short J14 pin 7 (GND) and pin 8 |

The J14 pinout is as follows.

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 3 | UART2 RXD (debug) | 4 | UART2 TXD (debug) |
| 5 | Disable auto power-on | 6 | Disable auto power-on |
| 7 | GND | 8 | SYS_RESET |
| 9 | GND | 10 | FORCE_RECOVERY |
| 11 | GND | 12 | SLEEP/WAKE (power button) |

{{< note warn >}}
TX/RX on pins 3 and 4 is reversed from one document to another. The carrier board
specification says pin 3 is RXD and pin 4 is TXD, and the
[Board Automation documentation](https://docs.nvidia.com/jetson/archives/r36.5.2/DeveloperGuide/AT/BoardAutomation.html)
says pin 3 is TXD and pin 4 is RXD. If there is no output, swap the two wires.
{{< /note >}}

Pins 8 and 10 of the 40-pin header also have a UART, but it is not the debug console.
UEFI and early boot logs come out only on J14. The USB-C port also shows up as a serial
device, but only after the kernel is up.

Powering on as soon as power is applied is the default, so switching the PoE port off
and on is enough to reboot. A jumper on pins 5 and 6 turns this behavior off, so I will
not fit one.

The carrier board cannot take PoE directly. An 802.3at splitter provides 12V into the
barrel jack. 12V is within the 9 to 20V range. An 802.3at splitter is limited to 25.5W,
which is about 2A at 12V. The UCTRONICS UC-3AT-NX is 19V 1.3A with a 5.5 × 2.5mm plug,
but it is sold for the Xavier NX and I have not confirmed a case of it being used on an
Orin Nano.

Entering recovery mode requires shorting pins 9 and 10. Doing that with nobody present
needs a separate relay on those two pins. At first I will do it by hand. If `lsusb` on
the host shows `0955:7523` (8GB module) or `0955:7623` (4GB), it is in recovery mode.

Network boot is done with UEFI PXE. The Jetson Linux 36.x documentation has a procedure
for setting up a PXE server with isc-dhcp, tftpd-hpa and NFS
([Flashing Support](https://docs.nvidia.com/jetson/archives/r36.4/DeveloperGuide/SD/FlashingSupport.html)).

### Radxa

{{< note todo >}}
I wrote this section assuming the board is a Radxa Dragon Q6A. If the model is different, all the values change.
{{< /note >}}

The sources are the [product documentation](https://docs.radxa.com/en/dragon/q6a) and the
[UART debug documentation](https://docs.radxa.com/en/dragon/q6a/system-config/uart-debug).

| Item | Value |
|---|---|
| Size | 85 × 56mm |
| Power | 12V only. One of USB-C (PD or fixed 12V), the 3-pin power header, or a PoE HAT |
| Required power | 18W minimum (12V 1.5A). 24W (12V 2A) or more when using USB 3.1 and PCIe |
| Console | 40-pin header pin 8 (TX), pin 10 (RX), pin 6 (GND) |
| Voltage, speed | 3.3V, 115200 8N1 |
| Boot firmware | Onboard 32MB SPI NOR |
| EDL | Hold the EDL button while applying power, then release. Connecting the USB 3.1 Type-A port to the host with an A-to-A cable makes it show up as `05c6:9008`. The tool is `edl-ng` |

I thought the UART on a Qualcomm-family board might be 1.8V, but the product brief says
all GPIOs are 3.3V. The UART documentation itself does not state the voltage. Before
connecting, I will measure the TX pin with a multimeter.

For PoE, Radxa's [25W PoE+ HAT 12V](https://radxa.com/products/accessories/25w-poe-plus-hat-12v)
lists this board as compatible. It is 802.3at and supplies 12V 2.1A. Using it instead of
a splitter means one less cable.

{{< note todo >}}
The documentation does not state whether the board powers on without the button when 12V
is applied. If it does not, cycling it through the PoE port will not work. Entering EDL
also requires pressing the button by hand, and I could not find a way to do it remotely
in the documentation.
{{< /note >}}

In the mainline kernel, `arch/arm64/boot/dts/qcom/qcs6490-radxa-dragon-q6a.dts` went
into v6.19-rc1 (commit ef254b12ec60). In this device tree the console is uart5 and
appears as `ttyMSM0`. I have not verified the console name in the vendor image.

### SiFive

I will fill this in after confirming the model. If it is a model that uses an ATX power
supply, PoE cannot be used and it may not fit on a 10-inch shelf either.

## Serial wiring and device names

With four USB-UART adapters plugged in, they show up as `/dev/ttyUSB0` through
`/dev/ttyUSB3`, but the numbers change with the order they were plugged in or the boot
order. Each adapter gets a fixed name.

First look at the adapter's serial number.

```bash
udevadm info -q property -n /dev/ttyUSB0 | grep -E 'ID_SERIAL_SHORT|ID_PATH='
ls -l /dev/serial/by-id/
```

If the serial number differs per adapter, write udev rules with that value.

```
# /etc/udev/rules.d/70-board-farm.rules
SUBSYSTEM=="tty", ENV{ID_SERIAL_SHORT}=="<RPi5 adapter serial>",   SYMLINK+="farm/rpi5"
SUBSYSTEM=="tty", ENV{ID_SERIAL_SHORT}=="<Jetson adapter serial>", SYMLINK+="farm/orin"
```

```bash
sudo udevadm control --reload && sudo udevadm trigger
ls -l /dev/farm/
```

If the adapters all report the same serial number, bind them to the hub port position
with `ID_PATH`. In that case, moving an adapter to another port on the hub changes its
name.

labgrid does the same job without udev rules, through `match` on `USBSerialPort`. The
rules are for attaching directly with `picocom` or `tio`.

When wiring, put the same label on both ends of every wire, and before applying power
check that TX and RX are crossed and that VCC is left open.

## Host

The host is on the same network as the switch and serves TFTP and NFS. The configuration
below is taken from the
[network boot tutorial](https://www.raspberrypi.com/documentation/computers/remote-access.html#network-boot-your-raspberry-pi)
in the Raspberry Pi documentation. The addresses are the tutorial's examples
(`10.42.0.0/24`, server `10.42.0.211`).

```bash
sudo apt install dnsmasq nfs-kernel-server tcpdump
sudo mkdir -p /tftpboot /nfs/rpi5
```

dnsmasq runs as a proxy DHCP server. The existing router hands out addresses, and
dnsmasq only adds the boot information. The address in `dhcp-range` is the broadcast
address of that network.

```
# /etc/dnsmasq.d/board-farm.conf
port=0
dhcp-range=10.42.0.255,proxy
log-dhcp
enable-tftp
tftp-root=/tftpboot
pxe-service=0,"Raspberry Pi Boot"
```

```
# /etc/exports
/nfs/rpi5 *(rw,sync,no_subtree_check,no_root_squash)
/tftpboot *(rw,sync,no_subtree_check,no_root_squash)
```

```bash
sudo systemctl restart dnsmasq
sudo exportfs -ra
```

## RPi5 network boot

Network boot is done by the bootloader in the EEPROM. Only the onboard wired Ethernet
works. The tutorial is written for the Pi 4 and has no separate Pi 5 section.

1. Boot once from an SD card and change the bootloader configuration.

   ```bash
   sudo rpi-eeprom-config --edit
   ```

   ```
   BOOT_UART=1
   BOOT_ORDER=0xf21
   ```

   `BOOT_ORDER` is read from the rightmost digit. `1` is the SD card, `2` is network, and
   `f` means start over from the beginning. `0xf21` looks at the SD card first and goes
   to the network if there is none. `BOOT_UART=1` makes the bootloader print what it is
   doing to the debug UART. If the default configuration has `NET_INSTALL_AT_POWER_ON=1`,
   delete it.

2. Note down the serial number. The bootloader first looks on TFTP for a folder named
   after the serial number.

   ```bash
   grep Serial /proc/cpuinfo | cut -d ' ' -f 2 | cut -c 9-16
   vcgencmd bootloader_config
   ```

3. On the host, put the boot partition and the root filesystem in place.

   ```bash
   sudo mkdir /tftpboot/<serial>
   sudo cp -r <boot partition of the SD card>/* /tftpboot/<serial>/
   sudo rsync -xa <root partition of the SD card>/ /nfs/rpi5/
   ```

4. In `/tftpboot/<serial>/cmdline.txt`, replace everything from `root=` onward. If there
   is an `init=`, delete it.

   ```
   console=serial0,115200 root=/dev/nfs nfsroot=10.42.0.211:/nfs/rpi5,vers=3 rw ip=dhcp rootwait
   ```

5. In `/nfs/rpi5/etc/fstab`, delete the SD card entries and mount the boot folder over NFS.

   ```
   10.42.0.211:/tftpboot/<serial> /boot/firmware nfs defaults,vers=3 0 0
   ```

6. Remove the SD card and apply power. Watch the bootloader log over serial and the
   requests on the host.

   ```bash
   sudo tcpdump -i <interface> port 67 or port 69
   journalctl -fu dnsmasq
   ```

{{< note todo >}}
The documentation has no list of which files the Pi 5 requests over TFTP and in what
order. Capture it with `tcpdump` and write it down. The tutorial says to try turning off
STP on the switch if it does not boot.
{{< /note >}}

Once this works, changing the kernel becomes a matter of replacing the kernel image and
device tree in `/tftpboot/<serial>/` and switching the PoE port off and on.

## labgrid configuration

On the RPi5 the bootloader goes straight to network boot, so there is no U-Boot stage. A
`ShellStrategy` that applies power and waits for the login prompt is enough. The
following is the example from the labgrid documentation adapted to this setup, and I
have not run it yet.

```yaml
# environment.yaml
targets:
  rpi5:
    resources:
      USBSerialPort:
        match:
          ID_SERIAL_SHORT: '<RPi5 adapter serial>'
        speed: 115200
      NetworkPowerPort:
        model: 'poe_mib'
        host: '<switch IP>'
        index: 3            # switch port the RPi5 is plugged into
    drivers:
      NetworkPowerDriver:
        delay: 5.0          # seconds between off and on
      SerialDriver: {}
      ShellDriver:
        prompt: 'root@[\w-]+:[^ ]+ '
        login_prompt: ' login: '
        username: 'root'
      ShellStrategy: {}
```

```python
# test_boot.py
def test_boot(target):
    strategy = target.get_driver("ShellStrategy")
    strategy.transition("shell")          # power-cycle and wait until login
    shell = target.get_driver("ShellDriver")
    stdout, _, rc = shell.run("uname -r")
    assert rc == 0
```

```bash
python3 -m venv ~/labgrid-venv && . ~/labgrid-venv/bin/activate
pip install labgrid
pytest --lg-env environment.yaml test_boot.py
```

Boards that boot through U-Boot use `UBootDriver` and `UBootStrategy`. With a command
such as `net: 'run netboot'` written in the `boot_commands` of `UBootDriver`, it stops
the bootloader over serial and enters that command. The SiFive will probably fall into
this case.

If the SiFive runs from a smart plug, only the `model` of `NetworkPowerPort` changes.

```yaml
      NetworkPowerPort:
        model: 'shelly_gen2'
        host: 'http://<plug IP>'
        index: 0
```

## Assembly order

I go all the way through with one RPi5, then attach the rest.

1. Assemble the rack and decide the shelf positions. Mount the switch and the host.
2. Install Ubuntu on the host and log in to the switch's management UI. Enable SNMP.
3. Use `snmpset` to see whether PoE on an empty port turns on and off.
4. Power the RPi5 from USB-C, connect a USB-UART to the debug connector and see whether the console comes out.
5. Pin the names with udev rules.
6. Change the RPi5's EEPROM and boot it from the network without an SD card.
7. Fit the PoE HAT and remove USB-C power. Switch the switch port off and on and see whether it reboots.
8. See whether labgrid's `test_boot` passes.
9. Replace the places temporarily connected with Dupont wires with ferrules and block terminals, and label them.
10. Move on to the next board.

## Buying list

These are the things to buy after the rack. A few items changed from the first list to
reflect what I confirmed above.

| Priority | Item | Qty | Notes |
|---|---|---|---|
| 1 | Mini PC (N100 class, 16GB RAM) | 1 | |
| 2 | Managed PoE+ switch | 1 | 212mm wide or less, PoE budget of 68W or more, port power controllable from a script |
| 2 | Short LAN cables (0.25 to 0.5m) | 6 | |
| 3 | USB-UART adapters (3.3V, terminal type) | 4 | Ones with distinct serial numbers |
| 3 | JST-SH 1.0mm 3-pin cable | 1 | For the RPi5 debug connector |
| 3 | Powered USB hub (7 ports or more) | 1 | |
| 4 | PoE HAT for RPi5 | 1 | After confirming it can be used together with the Hailo |
| 4 | 802.3at PoE splitter, 12V output, 5.5 × 2.5mm | 1 | For the Jetson |
| 4 | Radxa 25W PoE+ HAT 12V | 1 | A splitter can replace it |
| 4 | Smart plug | 1 | For the SiFive. One that has a labgrid backend |
| 5 | Extra shelves, power strip, velcro ties, labels | As needed | |
| 6 | Keystone panel, ferrule crimper set, SD-mux, HDMI capture | Later | |

To save money, priority 2 can be swapped for an ordinary gigabit switch and four smart
plugs, and the PoE parts in priority 4 dropped. Even then, the labgrid configuration
differs only in `model`.

## Things to watch out for

- Distinguish the serial RJ45 ports from the PoE LAN ports by color and label. Passive
  PoE equipment can destroy a UART.
- A board's UART is TTL level. It must not be connected directly to an RS-232 console server.
- Measure the UART voltage before connecting. The three boards above are 3.3V according to the documents.
- Mainline kernel support for the Jetson and Qualcomm boards is limited. Whether to run
  the vendor kernel or mainline has to be decided per board.
- The SNMP community is fixed to `private`, so do not expose the switch's management
  port to an outside network.

## Not decided yet

- The exact model names of the Radxa board and the SiFive board
- How to use PoE and the Hailo together on the RPi5
- The PoE switch model
- Whether to buy a new mini PC
- The CI system: GitLab CI, a self-hosted GitHub Actions runner, and so on
