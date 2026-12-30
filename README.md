# Oslo Dawn Patrol

Ride the real 35.8 km Oslo Dawn Patrol loop in 3D, indoors on your own smart trainer. It runs in the browser: nothing to install, no account, no subscription.

**[▶ Open the simulator](https://pthorsen26.github.io/oslo-dawn-patrol-sim/)** (Chrome or Edge on a computer, about 44 MB) · **[User manual](https://pthorsen26.github.io/oslo-dawn-patrol-sim/docs/)**

![The rider on Ekebergveien in the simulator, with power, speed, map and road profile on the screen](docs/img/screen.jpg)

- **The whole loop as a 3D model**, 578 m of climbing, from the red gnome statue in Oslo gate by Kolbotn and Svartskog and back along the fjord.
- **Speed from your watts**, your weight, the gradient, and air and rolling resistance. No hidden bonus.
- **Three ways to ride:** alone or against ghosts of your own best times, or in Group 1 or Group 2 behind two road captains.
- **Your ride as a FIT file**, and upload to Strava if you connect it with your own key.
- **Private:** everything you enter stays in your browser.

No trainer at hand? Press **Try without a trainer** and use the keyboard.

## What works with what

| | |
|---|---|
| **Browser** | Chrome or Edge on a computer with Bluetooth. Not Firefox or Safari, and not iPhone or iPad. |
| **Smart trainers** | Trainers with the Bluetooth standard FTMS, or with the Zwift protocol for virtual shifting. |
| **Wahoo KICKR CORE (original)** | Through the Zwift protocol or FTMS, depending on its firmware. |
| **Power-only trainers and power meters** | You get speed from your watts, but the resistance does not follow the gradient. |
| **Shifting** | Arrow keys, Zwift Ride controllers, or the ordinary gears on your bike (choose it under “Gears”). |
| **Heart rate** | Any strap with the standard Bluetooth heart-rate service. |

The table shows what the simulator is built for. Few devices have been tried in practice so far. Please [tell us how yours works](https://github.com/pthorsen26/oslo-dawn-patrol-sim/issues/new/choose).

## Status: beta

Known limits:

- Tested on real equipment: Wahoo KICKR CORE (first version), Zwift Ride buttons, a Bluetooth heart-rate strap and Strava upload, in Chrome on Windows. Other trainers, Edge and macOS should work but have had little or no testing: please report how it goes.
- You connect the devices again each time you open the page. That is how web Bluetooth works here.
- It needs a graphics card that can draw 3D. The picture adapts, but old computers may be too slow.
- The 3D world is a simplified model. Houses, colours, trees and fences differ from reality in places. Press **M** while you ride to report one.
- There is no riding together with others over the internet.
- Zwift Ride controllers with newer firmware may have to be unlocked by starting Zwift once.

See the [change log](CHANGELOG.md) for what is new.

## Report a problem or an idea

Use **Report a problem or idea** in the simulator; it fills in the form for you. All you need is a free GitHub account. Or write [here on GitHub](https://github.com/pthorsen26/oslo-dawn-patrol-sim/issues/new/choose). Reports are public.

## Licence and credits

Free to use for your own, non-commercial riding. All other rights reserved; see [LICENSE](LICENSE). Map data and other third-party parts keep their own licences: © OpenStreetMap contributors (ODbL), © Kartverket (CC BY 4.0) and more in [CREDITS.md](CREDITS.md). See also [PRIVACY.md](PRIVACY.md).

A private hobby project. You ride at your own risk. It is not made by, or affiliated with, Zwift, Wahoo, Strava or the Oslo Dawn Patrol organisers; the names belong to their owners.
