---
title: "A Second Life for the Dropcam Pro"
date: 2026-12-15
meta: "Embedded Systems"
url: https://lispmeister.github.io/deeprecursion/posts/2026-12-15-dropcam-pro.html
---

# A Second Life for the Dropcam Pro

On December 6, our Dropcam Pro squeezed 9 hours, 56 minutes and 33 seconds of video into two seconds. At least, that’s what the timestamps said. The frames kept coming.

That was progress. A day earlier we had moving pictures in VLC and a still life in Home Assistant.

Google [ended support for Dropcam and Dropcam Pro](https://support.google.com/googlehome/answer/9257288) on April 8, 2024. We lost the feed in the Nest app. The little black camera on its stand still had a working sensor, a hardware H.264 encoder and a perfectly good Wi-Fi radio.

We turned ours into a local IP camera. Home Assistant can show live video, record it and switch on night vision. It can also turn the little blue light on. So can the camera itself. What does that light actually tell us?

*The [interactive diagram](2026-12-15-dropcam-pro.html#signal) follows a picture from the camera to Home Assistant and an LED command back. Switch the light off, simulate an encoder stall and see what happens when the video service restarts.*

## One USB cable, two kernels

[weegeeday](https://github.com/weegeeday) had already worked out how to get local access, written a replacement for Nest’s `connect` program and built a Home Assistant integration. We forked all three projects and adapted them to our Dropcam Pro, hardware version 3, known to its Linux kernel as *Coconut*.

One of the bugs we fixed in [Dropcam-Rooter](https://github.com/lispmeister/Dropcam-Rooter) was a file transfer that hung after the last byte had arrived. We knew it was the last byte because the Pro’s configuration partition is exactly **3 MiB**. All 3,145,728 bytes were on disk. The script was still waiting for OpenBSD netcat to exit.

The host now stops the receiver when it has the full image and rejects a short read. Sending the image back had the complementary problem. Both ends waited for the other to hang up. The host now closes its sending side as soon as the last byte goes out, so the camera sees end-of-file.

Then we rebooted and our Ethernet port turned into a disk called “Nest Cam Setup.”

Same cable, same camera. The temporary Linux kernel running in RAM had USB Ethernet built in. The kernel on the camera normally presented a setup disk to the computer instead. We could bring Ethernet back during startup, only to have the stock boot script reclaim the port *after our code had finished*.

That last detail explains the loop in [our December 15 patch](https://github.com/lispmeister/Dropcam-Rooter/commit/4b1c80ed51f2409b95afd3285332d72045f539c3). When the Ethernet driver is available, the startup script restores the link. Then it checks the interface address **twelve more times, five seconds apart**. If the disk takes over again, the script restores the link again.

Wi-Fi had its own timing problem. The radio could still be down when the software tried to join the network. The script now brings the interface up first, checks whether the firmware has already started a Wi-Fi client and asks it to reconnect if the interface goes down again.

We wanted both links for a reason. When the video froze on Wi-Fi, the camera could still tell us what it was doing over USB.

## How the installer grew from 54 lines to 288

The [original installer](https://github.com/lispmeister/Droprcam/blob/8554eb50acf92164862da34c5bcd588ec3961848/install_to_camera.sh) copied Droprcam to the camera, updated the boot script, rebooted and waited for the HTTP API to answer. By the time we’d finished, [install_to_camera.sh](https://github.com/lispmeister/Droprcam/blob/968823e98707b21e167a384238a1a5e660e98d00/install_to_camera.sh) had grown to 288 lines. A fair number of them are devoted to finding out whether the camera actually did what we asked.

Even a successful command could be hard to recognize. The camera echoed the command we sent, including the word we’d asked it to print on success. A search for that word could succeed **before the command ran**. The installer now keeps the session open and waits for the confirmation on a line by itself.

On the Linux host, [setup.sh](https://github.com/lispmeister/Droprcam/blob/968823e98707b21e167a384238a1a5e660e98d00/setup.sh) prepares USB networking, remembers our NTP and syslog servers and cross-compiles the camera software for ARM. The installer checks the USB route and the startup script from Dropcam-Rooter. It saves the original script, configures log forwarding and checks SHA-256 digests on the camera before replacing the boot and time service files.

Then we hit a bug in the one command we’d taken for granted. The firmware’s `reboot` segfaulted. The installer now flushes pending writes, forces a restart and [checks that the camera goes away](https://github.com/lispmeister/Droprcam/blob/968823e98707b21e167a384238a1a5e660e98d00/install_to_camera.sh#L226-L267) before waiting for it to come back.

### A new SSH server on a 2015 kernel

The camera’s [2014 SSH server](https://github.com/lispmeister/Droprcam/blob/968823e98707b21e167a384238a1a5e660e98d00/wiki/HOWTO.md#L35-L39) needed SHA-1 compatibility settings on a modern OpenSSH client. We upgraded it to **Dropbear 2026.94**, [statically linked with musl](https://github.com/lispmeister/Droprcam/blob/968823e98707b21e167a384238a1a5e660e98d00/ssh/build-dropbear.sh#L21-L45) so it could run on the camera’s original [Linux 2.6.38.8 kernel](https://github.com/lispmeister/Droprcam/blob/main/DROPRCAM-LINUX-UPGRADE.md).

Before reboot, the installer records the camera’s new Ed25519 host key. Once the HTTP API responds, the installer checks that the same camera came back and [logs in with our SSH key](https://github.com/lispmeister/Droprcam/blob/968823e98707b21e167a384238a1a5e660e98d00/install_to_camera.sh#L269-L286). Only then does it retire the old SSH executables. It also checks that the recovery console is listening only on USB.

What happens if we run the installer again? A [reinstallation test](https://github.com/lispmeister/Droprcam/blob/968823e98707b21e167a384238a1a5e660e98d00/tests/test-install.sh#L32-L56) adds a second operator, then reinstalls the first. The camera must keep its identity, preserve the restrictions on the original key and end up with exactly one copy of each key. SSH logins require public keys. Given the age of the kernel, I’d still keep this camera on an isolated network.

### The camera thought it was 2004

The computer collecting the logs said December 2026. The camera [said it was 2004](https://github.com/lispmeister/Droprcam/blob/968823e98707b21e167a384238a1a5e660e98d00/AGENTS.md#L60). For those early messages, the best timestamp we had was the one the computer added when each message arrived.

The installer checks the time service file before reboot. Synchronizing the clock has to wait. Linux runs the startup scripts before Wi-Fi is ready, so our [time service](https://github.com/lispmeister/Droprcam/blob/968823e98707b21e167a384238a1a5e660e98d00/logging/S99dropcam-time#L7-L31) waits in the background for a route to our local NTP server, then starts BusyBox’s `ntpd`. Once the system clock is in sync, the service writes UTC to the camera’s hardware clock. That gives the next boot a head start, even before the radio comes up.

A separate [log entry confirms the clock write](https://github.com/lispmeister/Droprcam/blob/968823e98707b21e167a384238a1a5e660e98d00/wiki/HOWTO.md#L120). Now we could line up a message from the camera with a freeze on the player. The ten-hour jump was still there. The video encoder keeps its own clock.

## Why VLC moved and Home Assistant didn’t

The stock RTSP server accepted one viewer at a time. Opening VLC to investigate a problem in Home Assistant could itself cause a problem in Home Assistant.

That explained why the two players couldn’t run together. Why did they behave so differently when we ran them one at a time?

The stream lost H.264 frame boundaries and a handful of frames could span several seconds on the camera’s clock. VLC showed pictures as they arrived, sometimes torn. Home Assistant’s player [waited for the next timestamp](https://github.com/lispmeister/Droprcam-HACS/commit/ffc2c7b1790ff0b097af99a975fa1cb7f48064e0).

In [Droprcam-HACS](https://github.com/lispmeister/Droprcam-HACS) we gave Home Assistant’s video relay, go2rtc, the one connection. Live view, snapshots and recordings all read from the relay. Copying the stream faithfully copied its defects, so we had FFmpeg re-encode it on the Home Assistant host and put a fresh timestamp on each frame using the host clock.

One defect you could measure with a ruler. The bottom 184 rows of the 1,080-line picture were smeared. The integration’s [default source](https://github.com/lispmeister/Droprcam-HACS/blob/main/custom_components/droprcam/stream.py) still crops the picture to the top **1920 × 896**. You can supply a clean source of your own to skip that processing.

## One encoder, two viewers

We could do better inside the camera. The firmware already had a service that delivered complete compressed pictures with their timestamps. Our fork of [Droprcam](https://github.com/lispmeister/Droprcam) reads those pictures once and serves them to multiple RTSP clients at `/stream1`. We could finally watch over USB and Wi-Fi at the same time.

The startup script launches our Go daemon in place of the Nest client. The daemon reads the board version and selects a [hardware profile](https://github.com/lispmeister/Droprcam/blob/main/hardware.go). The Pro gets its own settings for the AR0330 sensor, WM8974 audio chip, infrared filter and LEDs. The older HD models keep their 720p path.

The encoder can keep sending [metadata after the pictures stop](https://github.com/lispmeister/Droprcam/blob/968823e98707b21e167a384238a1a5e660e98d00/stream_integration_test.go#L222-L246). After ten seconds without picture data, Droprcam exits. The startup script waits five seconds and launches it again. A separate loop keeps Wi-Fi and the camera’s watchdog running throughout. We can restart the video service without rebooting the camera.

When the encoder ran at 29.97 frames per second and 1.5 Mbit/s, two viewers could fill the write queue and lose frames. We left the sensor running at 29.97 and settled on **1920 × 1080 at about 14.5 encoded frames per second and 1 Mbit/s**.

Then we opened the microphone and the video slowed down.

The microphone and intercom use separate HTTP requests. Both carry 16 kHz mono audio. Asking the chip for 16 kHz [changed its clock](https://github.com/lispmeister/Droprcam/blob/main/wiki/audio.md) and dragged native video capture down to about 11 frames per second. We left the chip running at 48 kHz and let ALSA convert the samples. Our [hardware test](https://github.com/lispmeister/Droprcam/blob/main/tools/pro-smoke.py) now exercises the microphone and speaker while two viewers decode video.

## The ten-hour jump

Back to December 6. We left FFmpeg decoding the Wi-Fi stream and throwing away the pictures. We kept the frame count, the media time and the camera logs. During one two-second interval, the media clock advanced **3,221,405,652 ticks**. At 90,000 ticks a second that’s nearly ten hours. Later it jumped backwards.

What caught our attention was how close that jump came to an exact multiple of 2³⁰. The low 30 bits of the encoder clock repeat every three hours and 19 minutes or so. How many of those periods fit in the jump?

*In the [clock experiment](2026-12-15-dropcam-pro.html#clock), subtract whole periods of 2³⁰ ticks from the captured interval and watch the elapsed time change.*

| Periods removed | Remaining ticks | Elapsed media time |
|---:|---:|---:|
| 0 | 3,221,405,652 | 9 h 56 min 33.396 s |
| 1 | 2,147,663,828 | 6 h 37 min 42.931 s |
| 2 | 1,073,922,004 | 3 h 18 min 52.467 s |
| 3 | 180,180 | 2.002 s |
| 4 | −1,073,561,644 | −3 h 18 min 48.463 s |

Subtract three periods and we’re left with **180,180 ticks, or 2.002 seconds**. There’s our missing interval.

We don’t hardcode three. For every picture, [the publisher](https://github.com/lispmeister/Droprcam/blob/968823e98707b21e167a384238a1a5e660e98d00/stream.go#L70-L79) picks the timestamp closest to the previous one that has the same low 30 bits as the new reading. This works because adjacent pictures arrive much less than half a period apart. A small step backwards is legal when frames arrive out of display order. A jump of several hours is quite a stretch.

The [regression test](https://github.com/lispmeister/Droprcam/blob/968823e98707b21e167a384238a1a5e660e98d00/stream_test.go#L48-L71) keeps the actual December 6 sample. It also checks all four 30-bit boundaries, including the one where the 32-bit RTP clock itself wraps around.

## What the blue light proves

On December 7 a viewer disconnected just after the camera logged a full write queue. We had one counter for all viewers, so we couldn’t even tell whether the two events belonged to the same connection. Now each viewer gets an ID, a count of dropped packets and a reason for disconnecting. One [test](https://github.com/lispmeister/Droprcam/blob/968823e98707b21e167a384238a1a5e660e98d00/stream_integration_test.go#L289-L361) deliberately stops reading from one socket and checks every picture that reaches the other.

Back to the blue light. When Home Assistant loads the integration, it [asks go2rtc for a JPEG](https://github.com/lispmeister/Droprcam-HACS/blob/7b400ac7579ad39bcf0ad1fd3aabed28be1db7ef/custom_components/droprcam/light.py#L61-L105). Once a picture comes back, the integration asks the camera to turn the LED blue. If you’ve switched the light off manually, the integration leaves it alone for the rest of that session.

But every time the startup script relaunches Droprcam, the daemon [sets the LED to blue](https://github.com/lispmeister/Droprcam/blob/968823e98707b21e167a384238a1a5e660e98d00/hardware.go#L193-L198) as it initializes the hardware. It does this before Home Assistant has seen a single new frame.

So we can have a dark camera sending perfectly good video, or a blue light and a blank screen. To find out whether the camera is working, we count the pictures that come out of the decoder. To catch the clock rolling over at least twice, we [keep counting for eight hours](https://github.com/lispmeister/Droprcam/blob/main/wiki/HOWTO.md#eight-hour-wi-fi-stability-test).
