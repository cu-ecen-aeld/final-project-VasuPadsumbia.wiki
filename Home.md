<html>
<body>
<!--StartFragment--><h1 data-section-id="miwdqw" data-start="198" data-end="240">Smart Weather Station – Project Overview</h1>
<h2 data-section-id="g3z195" data-start="242" data-end="268">Overview and Motivation</h2>
<p data-start="270" data-end="801">The goal of this project is to design and build a compact, low‑power smart weather station using a <strong data-start="369" data-end="394">Raspberry&nbsp;Pi&nbsp;Zero&nbsp;2&nbsp;W</strong>. The station will gather environmental data (temperature, humidity, and atmospheric pressure) using a <strong data-start="497" data-end="514">BME280 sensor</strong> and publish it over Wi‑Fi to a cloud dashboard. By tailoring a Buildroot Linux system for this board, I gain hands‑on experience configuring kernels, device trees, cross‑compiling software, and integrating hardware peripherals — skills directly drawn from our embedded Linux coursework.</p>
<p data-start="803" data-end="1257">The <strong data-start="807" data-end="832">Raspberry&nbsp;Pi&nbsp;Zero&nbsp;2&nbsp;W</strong> is an excellent platform for this project:<br data-start="875" data-end="878">
It combines a quad‑core 1 GHz Cortex‑A53 CPU and 512 MB of RAM (<a data-start="942" data-end="995" class="" rel="noopener" target="_new" href="https://www.adafruit.com/product/5291">adafruit.com</a>) with built‑in 2.4 GHz Wi‑Fi and Bluetooth (<a data-start="1040" data-end="1093" class="" rel="noopener" target="_new" href="https://www.adafruit.com/product/5291">adafruit.com</a>), and exposes a 40‑pin GPIO header for sensor connections. Its small footprint allows me to deploy the station in various locations, such as a backyard or balcony.</p>
<hr data-start="1259" data-end="1262">
<h2 data-section-id="1o6k2e6" data-start="1264" data-end="1284">High‑Level Design</h2>
<p data-start="1286" data-end="1572">Below is an abstract diagram of the system architecture. The Raspberry&nbsp;Pi&nbsp;Zero&nbsp;2&nbsp;W sits at the center, interfacing with sensors on one side and the network/cloud on the other. Sensor data is collected via I²C, processed on the Pi, and sent to a remote server/dashboard via MQTT or HTTP.</p>
[[https://github.com/VasuPadsumbia/Smart-Weather-Station/blob/main/images/SimpleSystemArchitecture.png]]
<hr data-start="1707" data-end="1710">
<h2 data-section-id="16yg06s" data-start="1712" data-end="1737">Choice of Build System</h2>
<p data-start="1739" data-end="2765">I chose <strong data-start="1747" data-end="1760">Buildroot</strong> over Yocto because of its simplicity and faster build cycles, which suit a small project and limited hardware resources. Buildroot’s minimalist design makes it easier to learn and use (<a data-start="1946" data-end="2074" class="" rel="noopener" target="_new" href="https://www.incredibuild.com/blog/yocto-or-buildroot-which-to-use-when-building-your-custom-embedded-systems">incredibuild.com</a>), and it now includes support for the Raspberry&nbsp;Pi&nbsp;Zero&nbsp;2&nbsp;W, with kernel and board files tested for HDMI, Micro‑SD, and Wi‑Fi functionality (<a data-start="2216" data-end="2311" class="" rel="noopener" target="_new" href="https://lists.buildroot.org/pipermail/buildroot/2021-October/312463.html">lists.buildroot.org</a>).<br data-start="2313" data-end="2316">
Although Yocto offers greater flexibility and a larger ecosystem (<a data-start="2382" data-end="2510" class="" rel="noopener" target="_new" href="https://www.incredibuild.com/blog/yocto-or-buildroot-which-to-use-when-building-your-custom-embedded-systems">incredibuild.com</a>), it also has a steeper learning curve and longer build times (<a data-start="2574" data-end="2702" class="" rel="noopener" target="_new" href="https://www.incredibuild.com/blog/yocto-or-buildroot-which-to-use-when-building-your-custom-embedded-systems">incredibuild.com</a>), which aren’t ideal for a solo project with a tight schedule.</p>
<hr data-start="2767" data-end="2770">
<h2 data-section-id="sxlv6s" data-start="2772" data-end="2792">Hardware Platform</h2>
<ul data-start="2794" data-end="3378">
<li data-start="2794" data-end="2964">
<p data-start="2796" data-end="2964"><strong data-start="2796" data-end="2806">Board:</strong> Raspberry&nbsp;Pi&nbsp;Zero&nbsp;2&nbsp;W, featuring a quad‑core 64‑bit ARM Cortex‑A53 CPU at 1 GHz and 512 MB LPDDR2 RAM (<a data-start="2910" data-end="2963" class="" rel="noopener" target="_new" href="https://www.adafruit.com/product/5291">adafruit.com</a>)</p>
</li>
<li data-start="2965" data-end="3199">
<p data-start="2967" data-end="3199"><strong data-start="2967" data-end="2984">Connectivity:</strong> Onboard 2.4 GHz Wi‑Fi (802.11 b/g/n) and Bluetooth&nbsp;4.2/BLE (<a data-start="3045" data-end="3098" rel="noopener" target="_new" class="" href="https://www.adafruit.com/product/5291">adafruit.com</a>); mini‑HDMI, USB OTG, and 40‑pin GPIO header (<a data-start="3145" data-end="3198" class="" rel="noopener" target="_new" href="https://www.adafruit.com/product/5291">adafruit.com</a>)</p>
</li>
<li data-start="3200" data-end="3309">
<p data-start="3202" data-end="3309"><strong data-start="3202" data-end="3214">Sensors:</strong> BME280 (temperature, humidity, pressure) via I²C; optional additional sensors via SPI or GPIO.</p>
</li>
<li data-start="3310" data-end="3378">
<p data-start="3312" data-end="3378"><strong data-start="3312" data-end="3322">Power:</strong> 5 V DC supply; optional UPS HAT for outdoor deployment.</p>
</li>
</ul>

## Open‑Source Components

| Component               | Role                                  |
|-------------------------|---------------------------------------|
| Python 3                | Application language                  |
| Flask                   | Local configuration and REST API      |
| paho-mqtt               | Publish sensor data to cloud broker   |
| Adafruit BME280         | Python library for BME280 sensor      |
| systemd (future opt.)          | Manage startup and service supervision|
| Prometheus client (future opt.)| Export metrics for monitoring         |


## Reuse of Previous Course Content
#### Cross‑Compilation Tools:
> I am reusing the toolchain setup and cross-compiling methodology from previous assignments for building Buildroot images and kernel modules.

#### Device Tree and Kernel Configuration:
> Skills developed in earlier labs for configuring the device tree and enabling I²C/SPI/Wi-Fi support are directly applied to ensure proper hardware integration.

#### Build Automation Scripts:
> Scripts like build.sh, clean.sh, save_config.sh, and runqemu.sh are adapted from earlier coursework and assignments, automating the process of configuring, building, cleaning, and testing the embedded system.

#### Overlay and Packaging Techniques:
> Techniques for rootfs overlays, custom package integration via base_external, and external tree management are reused from prior labs, making the build process modular and reproducible.

## Code Organization
Everything is maintained in a single repository:
[final-project-VasuPadsumbia](https://github.com/cu-ecen-aeld/final-project-VasuPadsumbia)

| Folder / Script    | Purpose                                    |
|--------------------|--------------------------------------------|
| app/               | Python application and sensor drivers      |
| base_external/     | Buildroot external tree for custom package |
| buildroot/         | Buildroot source/config                    |
| base_external/configs/           | Board defconfig and custom configs         |
| base_external/overlays/          | Rootfs overlays, service files, scripts    |
| docs/, images/     | Documentation and block/system diagrams    |

***

build.sh, clean.sh, save_config.sh, runqemu.sh	Build, clean, save config, run in QEMU scripts
## Team Role
All roles and responsibilities handled by:
Vasu Padsumbia
(Buildroot &amp; kernel configuration, sensor wiring/integration, application development, testing, documentation)

***

## Schedule and Sprint Planning
A detailed schedule, including sprint tasks and definitions of done, can be found on the Schedule wiki page. Sprint and task tracking is managed with the GitHub Projects board. All issues, blockers, and progress updates are maintained according to the course’s agile workflow.

👉 [Project Schedule](https://github.com/users/VasuPadsumbia/projects/2)
