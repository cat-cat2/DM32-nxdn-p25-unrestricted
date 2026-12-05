# DM32-nxdn-p25 --- NXDN-P25-DM32 Multimode Firmware for the Baofeng DM-32UV

**This project is a fork of**
[donttellmeimcute/DM32-nxdn-p25](https://github.com/donttellmeimcute/DM32-nxdn-p25).\
**Current repository:**
[cat-cat2/DM32-nxdn-p25-unrestricted](https://github.com/cat-cat2/DM32-nxdn-p25-unrestricted)\
**Current README:**
<https://github.com/cat-cat2/DM32-nxdn-p25-unrestricted/blob/main/README.md>

[![Gift me a radio on
Throne](https://img.shields.io/badge/Throne-Gift%20me%20a%20radio-ff69b4?style=for-the-badge)](https://throne.com/lyraarsgoetia)
[![Support me on
Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20me-ff5e5b?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/lyraarsgoetia)

**Want firmware for your radio?** Gift me one from my wishlist and I'll
port the firmware: **https://throne.com/lyraarsgoetia**

Join my Telegram group: https://t.me/+fGNVb8mR-eliYmMx

Open-source firmware for the **Baofeng DM-32UV** with **DMR, P25,
NXDN48, NXDN96, M17, YSF, and D-STAR**.

The VFO receives **commercial FM broadcasts** above 88 MHz and below 108
MHz. To listen to **105.7 MHz**, enter **1 0 5 7** and press **OK**.
This works with **RX past bands** disabled. AM reception begins at 108
MHz.

From **66 to 88 MHz**, inclusive, analog FM can be received with 12.5 or
25 kHz bandwidth in the VFO and saved channels. Sensitivity requires
testing on the DM-32UV.

Since November 17, 2026, this firmware has been built on the current
[RadioFoundry](https://github.com/RadioFoundry/RadioFoundry) (commit
`e89121e9`), which already includes P25 and NXDN, plus the changes from
this branch in
[`integration/current/base.patch`](integration/current/base.patch).

It is derived from
[Open25-DM32](https://github.com/tylerwatt12/Open25-DM32) by
tylerwatt12. Maintained by **lyra XE1POC**.

> Experimental firmware. Use at your own risk, only on frequencies for
> which you are licensed, and keep a backup of your radio.
>
> **Regarding AES-256:** Only for authorized commercial / Part 90
> systems that are permitted to use encryption. Do not use it on amateur
> radio bands: amateur radio communications must remain in the clear,
> even with a license.

## Digital modes

  -----------------------------------------------------------------------
  Mode                                Available in official build
  ----------------------------------- -----------------------------------
  DMR                                 Conventional Tier II and trunked
                                      Tier III with RX and TX

  P25                                 Conventional and trunked Phase 1
                                      with RX and TX

  NXDN48                              4,800 bit/s, 6.25 kHz channel,
                                      conventional and Type-C trunking

  dPMR                                Conventional 6.25 kHz AMBE+2 voice
                                      reception in memory channels.
                                      Experimental, requires an NXDN
                                      variant

  NXDN96                              9,600 bit/s, 12.5 kHz channel,
                                      conventional and Type-C trunking

  M17                                 Voice using Codec 2, CAN and
                                      destination selection. Experimental

  YSF                                 System Fusion V/D-1, DN and VW

  D-STAR                              DV simplex in the VFO and memory
                                      channels. Saving has been verified
                                      in software, with RF testing still
                                      pending
  -----------------------------------------------------------------------

## DM-32UV Codeplug Editor

Download
[`dm32-codeplug-editor.zip`](https://github.com/donttellmeimcute/DM32-nxdn-p25/releases/latest/download/dm32-codeplug-editor.zip)
from the same release as the firmware.

Extract the ZIP, open a terminal in that folder, and run:

**Windows:**

``` powershell
py -m http.server 8000 --bind 127.0.0.1
```

**Linux or macOS:**

``` bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://localhost:8000/codeplug/ in Chrome or Edge.

Turn on the radio normally, connect the two-pin programming cable, close
any flasher or program using the port, and select the programming
cable's serial port.

**English version:** Extract the editor ZIP from the matching release.
Run the command above from the extracted folder, then open
http://localhost:8000/en/codeplug/ in Chrome or Edge. Start the radio
normally, connect its two-pin programming cable, close the flasher, and
select the cable's serial port in the editor.

-   **P25 trunking:** Each RX list supports up to 64 talkgroups. The
    first 32 are also saved in the format shared with other modes.
-   **P25 hotspot:** If the SDR measures the P25 carrier 500 Hz above
    the programmed frequency, select `P25 TX offset` and try −500 Hz.
    The initial setting is 0 Hz and only affects the P25 transmitter.
-   **DMR:** The `CRC rejects` channel setting has three states.
    `Unchecked` accepts voice call headers and late entries with an
    incorrect CRC.
-   **Key protection:** Enable
    `Settings → Security → Set or change CPS read PIN`. Reads using this
    PIN omit traffic keys and Basic indexes. When returning the file to
    the same radio, the firmware preserves the installed keys. Keep your
    original backup to clone a radio. Full programming permission
    granted on the radio still allows access to the complete backup.
-   **NRFB 01.050:** The base detects the RF-B variant and the flasher
    recognizes its codec. This version also includes RadioFoundry fixes
    for AM on RF-B and the APRS audio path.

## Programming with CHIRP

The community provides a beta driver for
[PocketCHIRP](https://pocketchirp.com) and [CHIRP
Desktop](https://chirpmyradio.com).

-   **Latest driver (November 29, 2026):**
    [`pc_dm32uv_multimode.py`](https://github.com/user-attachments/files/35578823/pc_dm32uv_multimode.py),
    published by @mjwgeek in [issue
    #152](https://github.com/donttellmeimcute/DM32-nxdn-p25/issues/152).
    The PocketCHIRP update is awaiting publication by its author.
-   **Previous version:** [Driver with the name
    correction](https://github.com/donttellmeimcute/DM32-nxdn-p25/issues/116#issuecomment-7207860534),
    prepared with firmware `8ec4a85d`.

In CHIRP Desktop, enable Developer Mode (Help → Developer Mode) and load
the Python file using File → Load Module.

Look for the model **PC-DM-32UV Multimode**.

The updated driver is an external contribution and has not yet been
validated in this repository with the current firmware. Keep a copy of
your codeplug and test reading the radio before writing anything to it.

## Satellite Tracking

Choose the **P25 + NXDN + YSF + Satellite** firmware
(`modes-p25-nxdn-ysf-satellite`).

It includes pass predictions and Doppler adjustment in FM. This variant
frees RAM by omitting M17 and D-STAR.

Install the TLEs using the [RadioFoundry
client](https://github.com/RadioFoundry/RadioFoundry/blob/e51c5e81cdfc8af8c03f47c6c974d6fe14153e40/docs/user/18-satellite.md)
and open **Tools → Satellite**.

The calculation uses the GPS position and UTC time, or a fixed position
and a valid time reference.

## RSSI Graph

Open **Menu → Tools → RSSI Graph** to view the signal strength in dBm of
the tuned frequency, even when the squelch is closed.

-   **Up/Down:** Changes the window between 2, 5, 10, 20, and 30
    seconds.
-   **OK:** Switches between fixed scale (−150 to −30 dBm) and automatic
    scale.

The fixed scale maintains a consistent reference when rotating a
directional antenna. Gaps indicate that a receiver reading was missing.

## Monitor Scan and Experimental Morse

Monitor Scan scans a VHF/UHF frequency grid, uses RSSI to decide when to
try decoders, and keeps the radio in receive-only mode.

You can stop on a result, listen to it, and save the frequency as an RX
Only channel.

From the VFO, open the quick menu and press **\#** to open **Signals →
Nearby Scan**.

Select **Digital** to search for DMR, NXDN, YSF, and the other digital
modes enabled in the build.

The Morse tool decodes RF envelope pulses and allows you to practice
through the speaker using text, CQ, your callsign, and 73.

Under **Custom Modes** in the flasher, you can enable Monitor Scan,
Morse, or both alongside the digital modes in Full, Multimode, or DMR +
FM.

All three standard profiles start with both options disabled.

Hardware testing is still pending.

See [configuration, validation, and RF
limitations](docs/monitor-scan-cw.md).

## Status (November 24, 2026)

The latest installable release is available under
[Releases](../../releases). The flasher synchronizes the image published
by CI.

Host tests do not replace acoustic or RF measurements.

  ---------------------------------------------------------------------------------------------------------------------------------------
  Feature                             Status
  ----------------------------------- ---------------------------------------------------------------------------------------------------
  Base                                RadioFoundry `e89121e9`, installed and booting on the author's radio, plus
                                      `integration/current/base.patch`. Includes the P25/NXDN TX deviation measured on the HR_C7000
                                      (RadioFoundry #644).

  Quick digital selectors             In **Quick Menu**, **Code** edits NAC/RAN/DG-ID; **TG** enters the P25/NXDN group; **Dest** edits
                                      the YSF destination. These changes are temporary until the channel is saved.

  Zone Scan                           **Tools → Zone Scan Speed** adjusts the wait on inactive channels down to 25 ms. Digital signal
                                      acquisition time and call hang time are not shortened.

  P25/VW voice level                  IMBE encoder PCM input calibrated to ×4 (12 dB), with saturation but no overflow. Host gain and
                                      limit tests completed. Acoustic comparison over RF is pending.

  Dual watch                          The third DMR row selects a representation that preserves the complete color code alongside the PTT
                                      indicator; port of RadioFoundry #856 and its follow-up, with `uiSim --layout` reporting zero
                                      issues.

  DMon in NXDN dual watch             Each channel retains its own digital monitor when switching. Monitor press and release operate on
                                      the selected slot even if dwell changes to the other channel. Switching channels/VFO clears the
                                      latch. Host regression with two NXDN96 channels, 500 switches, and B→A switching between
                                      press/release. Noise from [#65](../../issues/65) still requires acoustic testing on the radio.

  YSF                                 V/D-1, DN and VW, DG-ID, Group/CQ destination and callsign metadata. RX selects AMBE or IMBE
                                      according to the received `DT`, even if TX is configured for another mode, and restores the TX path
                                      when finished. Cross-mode host regression with PCM frames and PTT. Confirmation with Pi-Star/radio
                                      remains open in [#64](../../issues/64).

  ARC4 DMR                            Motorola Enhanced Privacy (ALG `0x21`, 5-byte key) in TX/RX and late entry. Host tests and [user
                                      interoperability report](../../issues/28#issuecomment-7068964195).

  NXDN96 over the air                 DSD+ synchronizes and decodes NXDN96 calls from this firmware (November 18, 13:45: TG 91, RID 321,
                                      RAN 22, voice frames flowing).

  NXDN48/NXDN96 trunking (Type-C)     **New** (`nxdn-trunking.patch`). An NXDN channel with *Trunking* enabled (or the NXDN VFO) camps on
                                      the control channel (its RX frequency), decodes CAC, and follows `VCALL_ASSGN` assignments for its
                                      group, all-call messages, and calls to its unit ID (or all groups). **With TX:** registers
                                      (`REG_REQ`) and requests a voice channel with PTT (`VCALL_REQ`, Long CAC on the channel's TX
                                      frequency). When assigned, it transmits in RTCH on the input frequency of the voice channel.
                                      Frequencies can be determined through DFA (`SITE_INFO`, OFN/IFN) or a linear plan of base + number
                                      × spacing. **Radio:** *Trunking* row (Off/Group/All Groups) in the channel editor and tile 9
                                      *Tronc* in the NXDN VFO quick menu (`?` without registration, `*` on voice channel). **Web CPS:**
                                      Trunking, All Groups, plan base and spacing. Host tests cover CAC and Long CAC, registration,
                                      requests, queueing, rejection, grants, and UI flows. CAC encoding matches DSD-FME; Long CAC and
                                      messages follow SDRTrunk. **Not tested against a real NEXEDGE/Type-C site:** use only on an
                                      authorized system. Details in `docs/spec/nxdn-trunking.md` in the patch.

  NXDN TX                             The KN4SWB service monitor measured 19.3% FSK error and 993 Hz symbol deviation (nominal 1050 Hz)
                                      at 441.1125 MHz. **All-call ported:** a channel without a talkgroup now transmits all-call
                                      (`e6c105f`, `fix_dst()` in the NXDN engine, with host test). **40 Hz not portable:** the candidate
                                      fix (`d30230a`, `.flat_tx_hpf_hz = 40` in the old series' flat audio tap) has no equivalent in this
                                      build. NXDN TX uses the HR_C7000 native 4FSK engine, and TX RAM contains symbols, not audio, so
                                      there is no high-pass filter to pre-compensate. (`3e83541`, documented in `docs/spec/nxdn.md`).
                                      Gain and deviation are unchanged. KN4SWB remeasurement pending.

  Per-channel mode                    **Mode** row in each channel with FM, AM, DMR, P25, NXDN 4800, NXDN 9600, YSF, M17, and D-STAR.

  AM                                  Dedicated AM channel type, receive-only, at any frequency the receiver can tune (e.g. aviation
                                      band).

  Extended reception                  Enabled by default. Receive-only outside TX bands.

  Digital Monitor (DMon)              In P25 and NXDN: listens to calls from any group, NAC, or RAN on the channel. The popup follows the
                                      state published by the radio; `uiFlowTest` exercises the actual radio→UI order.

  AES-256 DMR                         Motorola format (FID `0x10`, ALG `0x25`, key ID 1--255). Compatible in both directions with factory
                                      DM-32UV firmware for group calls, simplex and through a repeater, according to the [over-the-air
                                      tests of
                                      `01da5d26`](https://github.com/donttellmeimcute/DM32-nxdn-p25/issues/40#issuecomment-7021512953).

  AES-256 P25                         TIA-102.AAAD-A format (ALGID `0x84`, 16-bit KID). The keystream matches OP25 for a reference key
                                      and MI. **Not tested against Motorola or another manufacturer.**

  AES-256 NXDN                        NXDN TS 1-D standard format (cipher 3, KID 0--63, VCALL_IV). Matches all 32 standard test vectors
                                      bit-for-bit. Late entry: decrypts starting from the next session (up to 1.3 seconds). **Not tested
                                      against Icom or Kenwood.**

  DMR Tier III                        Mobile station, enabled by default (`CONFIG_DMR_TRUNK`, `CONFIG_DMR_TRUNK_TX`): control channel,
                                      registration, group and private calls, short data (RadioFoundry). Not tested on a real system.

  P25 trunking                        Phase 1, enabled by default (`CONFIG_P25_TRUNK`): control channel, call following, and **trunked
                                      TX** (registration, affiliation, voice channel request with PTT) when the channel allows TX, has a
                                      unit ID and TG, and the system is not *receive-only* (RadioFoundry). Not tested on a real system.

  Motorola-style talk permit tones    DMR: MOTOTRBO chirp (four quick notes). P25 and NXDN: ASTRO 25 permit tone (three 910 Hz beeps)
                                      before transmitting. Disabled under Settings → Sound → Talk Permit Tone. The first DMR PTT after
                                      NXDN, FM, or P25 no longer transmits without voice: voice resumes through the speaker path on its
                                      first block, which the permit tone had left active (fix 0043 had been lost when changing bases;
                                      `3f1c173`, covered by host `ambeVoiceTest`). **Over-the-air confirmation of this first PTT is
                                      pending.**

  APRS, GPS, hotspot                  KISS TNC uses the programming cable at 115200 baud with **Tools → APRS → KISS on USB**. To receive
                                      AX.25, tune to the configured APRS frequency in FM. AFSK TX separates the analog microphone from
                                      the tones, and RX releases the audio before leaving the APRS channel. Software validated. Physical
                                      testing of this build remains pending.
  ---------------------------------------------------------------------------------------------------------------------------------------

## Base Change: What Is Lost and What to Do

The previous version (`ce281744`) was a series of patches on an older
RadioFoundry base. This version replaces it.

The following features are currently lost:

  -----------------------------------------------------------------------
  Previous                            Current
  ----------------------------------- -----------------------------------
  Four AES keys in EEPROM (`0x7C00`)  Keys are stored in the codeplug
  and the per-channel key in byte     keyring (Web CPS, Radio tab).
  `0x32`                              **Reload your keys** after updating
                                      and check channels that used AES.

  P25 Phase 2 (TDMA)                  Not included. (P25 trunked TX has
                                      returned with the current base: see
                                      status table.)

  Per-channel AES-256 in DMR (byte    Per-channel selection in the editor
  `0x32`)                             and on the radio. **Radio Default**
                                      uses the general privacy setting.

  "Pink" theme, free-text DMR         The Pink theme has returned as the
  messages                            Kawaii layer (`CONFIG_UI_KAWAII`,
                                      `7c972f0`): light pink theme
                                      throughout the UI and startup
                                      image. Free-text DMR messages from
                                      the old series are still absent;
                                      this base includes RadioFoundry's
                                      DMR SMS/TMS.
  -----------------------------------------------------------------------

On the author's radio, updating from the previous version preserved
channels and calibration.

Always create the backup offered by the flasher.

The previous patch series remains in `integration/radiofoundry/` and
`docs/` as historical material; it is no longer compiled.

## Hotspots, Repeaters, and Other Radios

The **TX** NAC/RAN must match the other device's settings. Pi-Star uses
NAC 293 and RAN 1.

NXDN 4800 is Icom's "VN" mode (6.25 kHz).

If the hotspot requires an offset of several hundred Hz, correct the
radio under **Settings → Advanced → Frequency Adjustment**.

The radio can also function as an M17 hotspot for an MMDVMHost with M17
and M17Gateway: the host encodes the frames, and the radio only
transmits them and returns what it receives.

A DM-32UV with a defective power switch or without a speaker can serve
as a dedicated DMR or M17 hotspot. See
[docs/radio-as-hotspot.md](docs/radio-as-hotspot.md) (bridging the
**BAT** and **SW** pads on the mainboard).

To change the group without editing the codeplug, open **Quick Menu →
TG** on a P25 or NXDN channel and enter the ID using the keypad or arrow
keys.

On YSF, **Quick Menu → Dest** edits the destination callsign.

**Quick Menu → Code** changes NAC, RAN, or DG-ID depending on the mode.

These values are temporary. Use **Save Channel** if you want to preserve
them.

### WIRES-X from the DM-32UV

On a YSF channel or VFO, open **Quick Menu → 9 WX**.

-   **Search Node:** Checks which node responds and displays the linked
    room.
-   **Connect by ID:** To change rooms, select this option, enter the
    five digits, and press **OK**.
-   **Disconnect:** Requests that the link be closed.

Wait for the status confirming the node connection before transmitting
with PTT.

For a WPSD or Pi-Star hotspot with YSFGateway, use the hotspot
frequencies, the radio's YSF callsign, and the deviation and DG-ID
settings expected by the hotspot.

For a conventional gateway, try **YSF Wide** and **DG-ID 00**.

To link to a Yaesu network repeater, the local node must provide WIRES-X
over the radio.

Check the five-digit ID in the gateway or network list you are using.

This implementation covers detection, direct connection, and
disconnection. RF interoperability testing with a physical radio is
still pending.

### DMR AES-256 with Factory Firmware

1.  In Baofeng CPS, open **Digital Encrypt Systems** and locate the
    **AES256** key (32 bytes) and its number in the **Encryption ID**
    column. Use the complete 64-character hexadecimal value in the key
    editor. The grid may hide the first eight characters.
2.  In Web CPS, open **Radio → AES-256 Keys**, enter the same value
    under **DMR** with the same **Key ID**, and select it in every
    channel that uses it. For example, a key in row **No. 1** with
    **Encryption ID 4** must be entered as **ID 4**.
3.  Save the codeplug and test a call in both directions using the same
    group, CC, and timeslot. Both radios must use AES-256 for this
    procedure. For AES-128, select **DMR AES-128** and a 32-character
    hexadecimal key on both radios ([#47](../../issues/47)). **ARC4**
    uses a 5-byte Motorola DMR key ([#28](../../issues/28)).

The factory backup importer requires keys to be manually reloaded and
assigned.

The location of **Encryption ID** in the `.data` file is still
unconfirmed.

[Interoperability report and backup format](../../issues/42)

In DMR, AES protects the voice. SMS/TMS and LRRP data are transmitted in
the clear.

Source and destination identifiers, including the talkgroup, and the
location transmitted as GPS Info remain visible in DMR signaling.

[Data encryption tracking](../../issues/70).

## Installation

**Selecting an AES-256 key per channel.**

Load the keys under **Radio → AES-256 Keys** in Web CPS.

Open a conventional DMR, P25, or NXDN channel and select the ID in its
AES-256 field.

You can also select it using the arrow keys under **Channels → Edit
Channel → AES-256 Key** on the DM-32UV and hold **OK** to save.

Each mode displays the IDs from its own keyring.

DMR supports **Radio Default**, which uses the general privacy setting.

P25 and NXDN support **Disabled**.

1.  Use the **Web Flasher**:
    https://donttellmeimcute.github.io/dm32-web-cps-flasher/ (desktop
    Chrome or Edge, Web Serial), or download the codec-free `.bin` image
    from the latest [release](../../releases). The flasher receives the
    version published by CI. If it still shows the previous version,
    wait for synchronization or download the `.bin` directly from
    GitHub.
2.  Put the radio into update mode: turn it off, hold **PTT + SK1**, and
    turn it on (green LED).
3.  The flasher creates a backup, obtains the AMBE codec from your own
    radio (or from the factory firmware file you select), and installs
    it alongside the firmware.

**Regarding AMBE:**

The AMBE+2 codec (DMR and NXDN voice) belongs to DVSI and Baofeng.

**It is not distributed here:** neither the release nor the repository
contains it.

It only passes between your radio, your files, and your browser.

Without it, FM, AM, and P25 (using free IMBE) work. DMR and NXDN require
the codec from your radio.

If you need the original file, Baofeng provides [official DM-32UV
firmware v1.01.048
(ZIP)](https://baofeng.s3.amazonaws.com/Baofeng_DM-32UV_Firmware_v1.01.048.zip),
linked from its [download
page](https://www.baofengradio.com/pages/download).

The flasher recognizes that ZIP in the original firmware selector.

There is no separate AMBE download hosted by this project.

The [DVSI public license, section
2.3](https://www.dvsinc.com/papers/DVSI%20End%20User%20Product%20Liceanse%20Agreement.pdf),
requires written consent to distribute its software to third parties.
This project does not have that permission.

## Experimental D-STAR DV

Select **D-STAR** under **Channels → Edit Channel → Mode** and hold
**OK** to save.

In the VFO, it can be selected under **Quick Menu → Mode**.

In the [Web
CPS](https://donttellmeimcute.github.io/dm32-web-cps-flasher/codeplug/),
open a channel, choose **D-STAR** under **Mode**, and write the
codeplug.

For NXDN, the editor's **Speed** option allows you to select 4800 or
9600 bit/s.

Configure your callsign under **Settings → My Radio → Radio Name**.

For an external hotspot, configure `RPT1` and `RPT2` in the D-STAR
channel in CPS.

For simplex, set the same frequency for RX and TX.

See [how to configure D-STAR and test the
echo](docs/dstar-experimental.md#external-hotspot).

## Building

Linux (or WSL) with the C-SKY toolchain (`tools/bootstrap_toolchain.sh`
and `tools/bootstrap_newlib.sh`; see [docs/build.md](docs/build.md)):

``` sh
python3 tools/build_current.py      # build/current: RadioFoundry e89121e9 + integration/current/*.patch
make -C build/current/tests/host voiceCipherTest nxdnEngineTestAes p25EngineTestAes
```

The image is located at:

`build/current/build/dm32/rfoundry_dm32.bin`

Encryption details: `docs/spec/air-encryption.md` inside the
`build/current` tree.

The flasher offers **Full**, **Multimode** (FM, DMR, P25, NXDN and YSF),
and **DMR + FM**.

To build one of them, use `--variant full`, `--variant multimode`, or
`--variant dmr-fm`.

Reduced variants are located at:

`build/current/build/dm32-<variant>/rfoundry_dm32.bin`

For a custom combination, repeat `--without` with the modules you want
to omit.

For example:

``` sh
python3 tools/build_current.py --without m17 --without dstar
```

Available modules are displayed with `--help`.

If you omit P25, D-STAR is also omitted.

If you omit P25, NXDN, and YSF, M17 is also omitted.

MDC-1200 uses the APRS AFSK modulator and is omitted when APRS is
disabled.

Install the image using **Use my own firmware build** in the flasher.

The default DM-32UV build disables the HTTP status server and DMR SFR
repeater to recover RAM.

The versions offered by the flasher include 220--230 MHz bench TX using
manual PTT in narrow FM.

The firmware limits drive power and checks PLL lock.

Use a 50 Ω dummy load to measure RF output.

The local option `--bench-tx-1p25m` generates a bench-named image at:

`build/current/build/dm32-bench-1p25m/rfoundry_dm32.bin`

The PA is outside its factory-calibrated range in this band.

In Mexico, the CNAF allocates 220--225 MHz to amateur radio and, from
225 MHz upward, to fixed and mobile services.

[National Frequency Allocation
Table](https://www.ift.org.mx/sites/default/files/c-erro-06-cnaf_06-22_version_accesible.pdf)

If you use `--tree`, choose a dedicated empty directory the first time.

When rebuilding in that directory, the tool resets the base commit and
removes untracked files outside `build/`.

**Automatic builds and releases:**

Every commit to `main` runs host tests and publishes the codec-free
variants, their manifests, and `SHA256SUMS` in the same release.

It then requests flasher synchronization if `FLASHER_TOKEN` is
configured.

The workflow uses source code and the C-SKY toolchain.

## Support the Project

Want support for another radio?

If you gift me one from my wishlist, I can develop firmware for it:

**https://throne.com/lyraarsgoetia**

You can also support development of the firmware and flasher on Ko-fi:

**https://ko-fi.com/lyraarsgoetia**

Supporting on Ko-fi or gifting a radio supports my development time.

The firmware is free and open-source (GPL-3.0-or-later). Support does
not purchase the firmware, early access, or the AMBE codec.

AMBE is not distributed here and still comes from your own radio.

## Credits and License

-   **Original Open25-DM32:** tylerwatt12 (KD8ZMM). You can support his
    work through [GitHub
    Sponsors](https://github.com/sponsors/tylerwatt12?metadata_project=open25-dm32)
    or [Ko-fi](https://ko-fi.com/kd8zmm).
-   **RadioFoundry:** The RadioFoundry Authors (MIT; notices preserved
    in the patch).
-   Per-channel mode with AM, extended reception, DMon in P25/NXDN,
    AES-256 in DMR/P25/NXDN, Motorola-style talk permit tones, and the
    previous patch series: **lyra XE1POC**.

The project is distributed under [GPL-3.0-or-later](LICENSE) unless
otherwise specified by an individual file (RadioFoundry code is MIT).

Source attribution for each component:
[docs/licenses.md](docs/licenses.md).

------------------------------------------------------------------------

## English Summary

Open firmware for the Baofeng DM-32UV with DMR (Tier II and Tier III),
P25 Phase 1, NXDN48/NXDN96, M17, YSF (V/D-1, DN and VW), D-STAR DV
simplex, FM and AM reception.

D-STAR is available in the VFO and saved channels. M17 and D-STAR are
experimental.

The build includes AES-256 voice encryption on DMR (Motorola format,
verified with factory DM-32UV firmware), P25 (TIA-102.AAAD-A format,
matches OP25's keystream), and NXDN (matches the NXDN TS 1-D test
vectors), plus Motorola ARC4 on DMR.

Since 2026-11-17, it builds on
[RadioFoundry](https://github.com/RadioFoundry/RadioFoundry)
(`e89121e9`) plus `integration/current/*.patch`. The old patch series is
no longer built.

Quick Code/TG/Dest selectors cover P25, NXDN, and YSF.

YSF RX follows the received VW/AMBE data type and restores the
configured TX voice path (host-tested); Pi-Star and on-radio
confirmation remain open in #64.

The dual-watch DMR row keeps the complete color code beside the PTT
indicator (RadioFoundry #856).

Motorola-style talk permit tones are included.

DMR PCM recovery after NXDN/FM/P25 is host-tested (`3f1c173`); hotspot
wake-up and over-the-air confirmation remain open in #62.

DSD+ decodes NXDN96 calls from this firmware (November 18: TG 91, RID
321, RAN 22).

An NXDN channel without a talkgroup now transmits all-call (`e6c105f`).

The 40 Hz NXDN TX pre-compensation (`d30230a`) has no equivalent in this
build. NXDN TX uses the HR_C7000 native 4FSK slot engine, not an audio
path, so it was documented as non-portable (`3e83541`) rather than
ported.

The current build supports P25 Phase 1 trunking TX.

Reload AES keys when migrating from the older patch series.

The pink theme has returned as the Kawaii layer (`7c972f0`).

Releases ship the image **without** the proprietary AMBE codec; the [Web
Flasher](https://donttellmeimcute.github.io/dm32-web-cps-flasher/)
obtains it from your own radio.

DMR AES-256 group calls were verified over the air in both directions
with factory Baofeng DM-32UV firmware, in simplex and through a
repeater.

In Baofeng CPS, **Encryption ID** is the over-the-air key ID. Use that
ID and the same complete 32-byte key when entering the key manually in
Web CPS.

[Interoperability report](../../issues/42)

DMR AES-256 protects the voice payload. SMS/TMS and LRRP data are
transmitted in the clear.

Source and destination IDs, including the talkgroup, and location sent
as GPS Info remain visible in DMR signaling.

[Packet data encryption tracking](../../issues/70).

GPL-3.0-or-later; RadioFoundry code is MIT.

**MDC-1200 ID on FM channels:**

An FM channel can transmit its 4-digit hexadecimal unit ID when a
transmission starts, ends, or both, and can decode received IDs
(displayed below the signal meter and then as the last ID heard).

Settings are per channel (ID type, Send ID, Own ID, Decode IDs on the
radio; Web CPS and CSV carry the same fields).

It consists of three patches on top of the others:

-   `integration/current/mdc1200-ptt-id.patch`
-   `mdc1200-decode.patch`
-   `mdc1200-editor.patch`

The first two modify firmware only; the third changes only `site/`.

It is disabled unless built with `CONFIG_MDC1200=y`.

`tools/build_current.py` enables it by default;
`python3 tools/build_current.py --no-mdc1200` leaves it out.

Tested on a DM-32UV against Motorola and Kenwood radios.

**Support:** Want firmware for another radio? Gift one from my wishlist
and I can port it:

https://throne.com/lyraarsgoetia

Support development on Ko-fi:

https://ko-fi.com/lyraarsgoetia

Donations support development time. The firmware is free
(GPL-3.0-or-later). Supporting does not buy the firmware, early access,
or the AMBE codec, which is not distributed here and still comes from
your own radio.

## Optional PINs on the DM-32UV

Under **Settings → My Radio**, you can enable each protection
separately.

Both are disabled by default.

-   **Power-on PIN:** Choose four digits. The radio requests them before
    starting normal operation. If you were already using a six-digit
    PIN, it will continue working after updating. When you change it,
    the new PIN will be four digits.
-   **CPS Read PIN:** Choose six digits. When you press **Read from
    Radio** in a compatible Web Editor, enter the PIN on the computer.
    To change or remove this PIN, the current PIN must be entered on the
    radio. To write to the radio or use an older CPS while protection is
    active, unlock programming from the radio.
