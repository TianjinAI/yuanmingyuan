English · [简体中文](README.zh-CN.md)

# Yuanmingyuan · 圓明園

A macOS live wallpaper that follows the light, seasons and weather across a lake, an imagined imperial study and a hillside village in Beijing’s Old Summer Palace.

![Spring evening on Fuhai Lake: the island halls of Pengdao Yaotai light up against the Western Hills](docs/screenshots/lake-spring-evening.jpg)

**Apple silicon · macOS 14 or later · about 190 MB installed**

> We aren’t archaeologists, or experts in China’s historic buildings and gardens. These scenes draw on old paintings and records, and also on our own imagination. Please enjoy them as works of art, not as an exact replica of the original garden.

The island buildings draw on the Qianlong-era *Forty Views of the Old Summer Palace*. Take a seat by the window of the Imperial Study, inspired by Qing court interiors, and watch the same lake through the lattice.

Three scenes ship in this release: **蓬島瑤臺 · Fuhai · Pengdao Yaotai** (the lake), **御書房 · Imperial Study** and, new in 0.3.0, **杏花春館 · Apricot Blossom Spring Villa** (the village). More scenes are coming.

**Free for personal use.** See the [licence](LICENSE).

## Made for three kinds of screens

Each scene is rendered separately for three screen shapes, so the composition fits each one. No single image is stretched or cropped to fit them all.

| Screen | Rendered at | 蓬島瑤臺 (lake) | 御書房 (study) | 杏花春館 (village) |
| --- | --- | :---: | :---: | :---: |
| MacBook built-in display | 3456 × 2234 (about 16:10) | ✓ | ✓ | ✓ |
| Ultrawide monitor | 3440 × 1440 (21:9) | ✓ | ✓ | ✓ |
| Monitor turned vertical (portrait) | 1440 × 2560 (9:16) | — | ✓ | ✓ |

With several displays connected, each one gets the layout that fits it best. Other screens, such as a 16:9 monitor, use the nearest layout, scaled to fill. The lake is a horizontal view, so **Matched** shows the study on a vertical monitor.

## The three scenes

### 蓬島瑤臺 · Fuhai · Pengdao Yaotai

| Summer morning | Autumn evening |
| --- | --- |
| ![Morning light on the lotus beds and the lake](docs/screenshots/lake-summer-morning.jpg) | ![Autumn foliage and lantern reflections at dusk](docs/screenshots/lake-autumn-evening.jpg) |

![Snow on the roofs and island rocks, with ice across the lake](docs/screenshots/lake-winter-snow.jpg)

### 御書房 · Imperial Study

![Spring sunlight on the calligraphy scroll to the left of the study window](docs/screenshots/study-spring-noon.jpg)

清高宗御臨趙孟頫詩帖　軸。國立故宮博物院，台北，CC BY 4.0 @ www.npm.gov.tw

![The winter moon through the lattice, with candles on the desk and the chest](docs/screenshots/study-winter-night.jpg)

清高宗御臨趙孟頫詩帖　軸。國立故宮博物院，台北，CC BY 4.0 @ www.npm.gov.tw

### 杏花春館 · Apricot Blossom Spring Villa

A farm village inside the imperial garden, rebuilt from its page in the 1744 *Forty Views*. Petals fall in spring, fireflies drift on summer nights, and geese cross in autumn.

![The village in apricot blossom, with the path climbing to the gate on the hill](docs/screenshots/village-spring-noon.jpg)

| Autumn noon | Spring night |
| --- | --- |
| ![The village and its hills in autumn colour](docs/screenshots/village-autumn-noon.jpg) | ![Lit windows across the village at night](docs/screenshots/village-spring-night.jpg) |

Each scene runs through morning, noon, evening and night in every season, with clear, cloudy, misty and rainy weather, and snow in winter. After dusk every lantern and candle flickers by itself, together with its glow and its reflection. The vertical inscription (圓明園・ followed by the scene name, with the 圓朙園 seal) is on by default in the screenshots and can be turned off in the menu.

## Download and install

1. Open **Releases** in this repository’s GitHub sidebar. Download `Yuanmingyuan-0.3.6-arm64.zip` and `SHA256SUMS` from the same release into Downloads.
2. In Terminal, verify the archive. Continue when the filename is followed by `OK`.

   ```sh
   cd ~/Downloads
   shasum -a 256 -c SHA256SUMS
   ```

3. Double-click the ZIP and drag **Yuanmingyuan.app** into **Applications**. Quit any previous copy before replacing it.
4. Open the app. The release uses an ad hoc signature without Apple notarization. If Gatekeeper blocks the first launch on macOS 15 or 26, dismiss the unidentified-developer warning, open **System Settings → Privacy & Security**, scroll to **Security** and click **Open Anyway** next to Yuanmingyuan. Authenticate and confirm **Open**. Use this exception only for a verified download you trust. [Apple’s instructions](https://support.apple.com/en-us/102445)
5. Look for the red 圓朙園 seal in the menu bar. **Launch at login** is optional. It becomes available in `/Applications` or `~/Applications`. If macOS asks for approval, click the menu item again to open Login Items.

## Menu and motion

- **Scene** applies to every display. Matched puts the lake on landscape screens and the study on portrait screens. Choose a scene to use it everywhere. **Rotate** moves through the scenes you tick under **Scenes in rotation**, every 30 minutes, 1 hour or 3 hours. The app adapts when displays change.
- **Time** follows sunrise and sunset at the selected place or stays on Morning, Noon, Evening or Night.
- **Season** follows the Mac’s local date or stays on Spring, Summer, Autumn or Winter. Spring starts in March, summer in June, autumn in September and winter in December.
- **Weather** starts on Clear. Try Cloudy, Mist, Light rain or Heavy rain, with snow replacing rain in winter. Rain rings follow the visible lake surface. Through the study window, the room and lattice occlude the weather.
- **Location** starts on Automatic and follows the Mac’s time zone. For more accurate sunlight, type a city and press Return to check the place name, or choose **Use this Mac’s location** for a one-time lookup. Click **Save** to keep the selection. If the city has a namesake, include the region or country.
- **Language 語言** follows the system by default. Select English, 简体中文 or 繁體中文 to change the interface immediately. The app remembers your choice.
- **Motion** starts on Full. Gentle limits motion to 10 fps, halves the density of falling rain, snow and water ripples and turns off glints. Battery power or Low Power Mode automatically switches Full to Gentle. Still keeps only fades when the time, season or weather changes. The checkmark shows the active mode.
- **Scene name 題字** toggles the vertical inscription: 圓明園・ followed by the scene name, with the 圓朙園 seal. The calligraphy always uses Traditional Chinese.
- **Music** starts off. Drag the volume slider to turn it on, and use the speaker button to mute it. It plays a looping YuE2 track with Chinese vocals and a six-second crossfade. A synthesized guqin plays if the track cannot load.
- **Birds · fly past now** sends cranes in front of the islands by day or geese across the moon at night. In the village, it sends a V of geese in autumn.
- **Pause** suspends motion and music. Motion also pauses on covered or sleeping screens. **Quit** reveals the usual desktop wallpaper.
- **About Yuanmingyuan → Credits & licences** shows the attribution and licence documents offline.

## Privacy

On a fresh install, the app works offline. **Automatic location** looks up a reference city in the Mac’s local time-zone tables. If the city is missing, the app estimates sunlight from the GMT offset. This needs no permission or network connection. Sunrise and sunset are calculated on the Mac.

**City search** sends the entered place name to Apple’s geocoding service on Return or Save. When upgrading from 0.2.0, the app also looks up a saved city that still has the old Beijing defaults. If that lookup fails, it uses the time zone for sunlight and retries the saved city on the next launch.

**Use this Mac’s location** asks macOS for permission only when clicked. The app requests a single fix. The original reading stays on the device. To find the city name, the app rounds the location to roughly a kilometre and uses Apple’s reverse geocoding service. Saving keeps the approximate location on the Mac.

**Weather → Automatic** is a separate opt-in that persists across launches. At most once every 30 minutes, the app contacts `wttr.in` over HTTPS. The service receives a city name, the public IP address and standard request headers. For ambiguous or region-qualified city searches and the GMT-offset fallback, the request uses rounded reference coordinates. For a Mac location lookup, weather uses the city name. Failed requests fall back to Clear. Choosing manual weather cancels a pending request and disables future requests.

## Uninstall

1. Turn off **Launch at login** and choose **Quit**. Remove any remaining Yuanmingyuan entry from **System Settings → General → Login Items**.
2. Move **Yuanmingyuan.app** to the Trash. To remove custom packs, first save any you want to keep, then remove `~/Library/Application Support/Yuanmingyuan`.
3. To clear saved preferences, run `defaults delete com.tianjinai.yuanmingyuan` in Terminal.

## Credits and licences

App and original scenes © 2026 TianjinAI. Free for personal use. You may not redistribute, sell, or extract and reuse the app, its scenes or images. [Licence](LICENSE)

The study features 清高宗御臨趙孟頫詩帖　軸 from 國立故宮博物院 Open Data. The image was cropped, digitally mounted and rendered under simulated lighting. [Museum record](https://digitalarchive.npm.gov.tw/Collection/Detail/2766?dep=P) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Music: AI-generated with YuE2-3B by m-a-p (https://huggingface.co/m-a-p/YuE2-3B), via ahmadw's MLX conversion (https://huggingface.co/ddalcu/YuE2-3B-MLX-Serve-8bit). The model weights are CC BY-NC 4.0; the model cards do not state terms for generated audio, so this track is offered under CC BY-NC 4.0, for non-commercial use only. The lyrics were invented by the model.

The 圓朙園 seal (app icon, menu bar and scene inscription) adapts public-domain outlines from Wikimedia Commons. Inscriptions use Kaiti or another locally available Mac font. See [NOTICE.md](NOTICE.md) for full credits and individual terms.

## Feedback

Share feedback or report a problem in **GitHub Issues** in this repository. For display issues, please include your macOS version, screen resolution and selected scene.
