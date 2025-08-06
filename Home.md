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

build.sh, clean.sh, save_config.sh, runqemu.sh	Build, clean, save config, run in QEMU scripts

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button aria-label="Copy Table" class="hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<hr data-start="5871" data-end="5874">
<h2 data-section-id="1sp2vq7" data-start="5876" data-end="5889">Team Roles</h2>
<p data-start="5891" data-end="6071"><strong data-start="5891" data-end="5937">All roles and responsibilities handled by:</strong><br data-start="5937" data-end="5940">
<strong data-start="5940" data-end="5958">Vasu Padsumbia</strong><br data-start="5958" data-end="5961">
(Buildroot &amp; kernel configuration, sensor wiring/integration, application development, testing, documentation)</p>
<hr data-start="6073" data-end="6076">
<h2 data-section-id="towc6s" data-start="6078" data-end="6109">Schedule and Sprint Planning</h2>
<p data-start="6111" data-end="6405">A detailed schedule, including sprint tasks and definitions of done, can be found on the <a data-start="6200" data-end="6222" class="cursor-pointer" rel="noopener">Schedule</a> wiki page.<br data-start="6233" data-end="6236">
Sprint and task tracking is managed with the GitHub Projects board.<br data-start="6303" data-end="6306">
All issues, blockers, and progress updates are maintained according to the course’s agile workflow.</p><!--EndFragment-->
👉 [[https://github.com/users/VasuPadsumbia/projects/2|Project Schedule]]
</body>
</html>

