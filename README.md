# Android Auto+  增加了中国的carlife协议、carwith协议

> [!NOTE]
> Yes, this is almost entirely written by an LLM. Do with that what you will.
> 本项目fork自 SensusAndroidAutoPlus， 没有任何的其他更改，只添加了carlife协议， 并且在我自己的volvo v60 2020款 T5车机上实测了。
> 有需要的朋友可以自己下载去玩。

Android Auto on the full screen of Volvo Sensus head units with software 3.2, by cable or Wi-Fi, with picture, touch, music and spoken directions,
and the song or the next turn on the driver display.
With the phone link set to **CarLife** the same app also works with Baidu CarLife+ over Wi-Fi.
It is an app of its own and changes nothing in the car's system.

> [!CAUTION]
> **Installing unofficial software can permanently damage your car's head unit.** This software is provided as is, with no warranty. You use it entirely at your own risk, and the authors accept no responsibility for any damage.
>
> **It is for the IHU 3.2 only.** [About the 3.0 and 3.1](docs/DETAILS.md#the-ihu-30-and-31)
>
> Apps have full access to the head unit. Only install apps from people you trust.

> [!IMPORTANT]
> **This project is not affiliated with Volvo or Google in any way**, and **no Volvo VBF files or firmware are included or will be provided.** "Android Auto" is a trademark of Google.

## How to connect

You need a Sensus **IHU 3.2** that has the car's own Android Auto, and an Android phone with Android Auto set up.

1. Install Android Auto+ with [Homebrew](https://github.com/aaayd/SPAppstore).
2. Turn off auto-launch of the car's own Android Auto. On an IHU 3.0 there is [a build that does without this](docs/DETAILS.md#beside-the-cars-own-android-auto).

**By cable:** plug the phone in with a data cable, in the socket that the car's own Android Auto uses, unlock it, and open Android Auto+. If nothing happens, try the car's other USB socket. Accept what the phone asks the first time.

**By Wi-Fi:** let the car join the phone's hotspot, tap *Start head unit server* in the phone's Android Auto settings, and open Android Auto+. That menu item
has to be [unlocked once](docs/DETAILS.md#wi-fi-once-on-the-phone).

**With CarLife (Wi-Fi only):** in Settings, set *Phone link* to *CarLife*. On the phone, open Baidu CarLife+ (or the CarLife plugin inside Xiaomi CarWith) and stay on the page where it waits for the car, with the phone's hotspot on. Let the car join that hotspot, then open Android Auto+. No cable and no Bluetooth are needed: the phone listens on its ports (`7240` to `9440`) and the app connects to it over the network. Music, spoken directions and touch work as with Android Auto.

CarLife sends a single video stream, so there is no separate map for the driver display; the song title and artist still show there, but no map or turn card. On the 9-inch portrait unit the app asks the phone for a portrait picture (768x1024); whether the phone lays its UI out vertically depends on the phone's app (CarWith has a portrait option, Baidu CarLife+ does not).

Settings, logs, the certificate and building it yourself: [docs/DETAILS.md](docs/DETAILS.md). The phone's side can be tested from a PC with `tests/carlife_probe.py`; notes on CarLife and CarWith are in [docs/XIAOMI_PROJECTION_RESEARCH.md](docs/XIAOMI_PROJECTION_RESEARCH.md).

## Thank you

A big thank you to **Joker**, for his IHU 3.0 and 3.1 implementation and for bringing maps to the driver display (DIM).

## Credits

- [OpenAuto Prodigy](https://github.com/mrmees/openauto-prodigy) and [open-android-auto](https://github.com/mrmees/open-android-auto) by mrmees, which this app is made after, and whose head unit certificate it reuses
- [aasdk](https://github.com/opencardev/aasdk) and [openauto](https://github.com/opencardev/openauto) by opencardev
- [OpenIHU](https://github.com/x119/OpenIHU) by X119 and [sensus-sdk](https://github.com/sls13n/sensus-sdk) by sls13n
- [FFmpeg](https://ffmpeg.org) by its developers: the decoder of the map, and the tables for the music
- [BearSSL](https://bearssl.org) by Thomas Pornin, and Google's [Material Symbols](https://github.com/google/material-design-icons)
- For the CarLife support: [carone](https://github.com/taksssss/carone) by taksssss and [QPlay](https://github.com/deku772/QPlay) by deku772, used as protocol references only

Everything in full, with licences: [THIRD-PARTY.md](THIRD-PARTY.md). Android Auto+ is under the [GPL 3.0](LICENSE).
