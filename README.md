# Oslo Dawn Patrol

Ride the real 35.8 km Oslo Dawn Patrol loop in 3D, indoors on your own smart trainer. It runs in the browser: nothing to install, no account, no subscription.

**[▶ Open the simulator](https://pthorsen26.github.io/oslo-dawn-patrol-sim/)** (Chrome or Edge on a computer, about 42 MB) · **[User manual](https://pthorsen26.github.io/oslo-dawn-patrol-sim/docs/)**

![The rider on Ekebergveien in the simulator, with power, speed, map and road profile on the screen](docs/img/screen.jpg)

- **The whole loop as a 3D model**, 578 m of climbing, from the red gnome statue in Oslo gate by Kolbotn and Svartskog and back along the fjord.
- **Along the road:** trees, shrubs and hedges with leaves and branches, and house colours, hedges and fences partly read from open street images.
- **Speed from your watts**, your weight, the gradient, and air and rolling resistance. No hidden bonus.
- **Three ways to ride:** alone or against ghosts of your own best times, or in Group 1 or Group 2 behind two road captains.
- **Your ride as a FIT file**, saved on your computer. Upload to Strava is optional, with your own key.
- **Private:** everything you enter stays in your browser.

No trainer at hand? Press **Try without a trainer** and use the keyboard.

## What works with what

| | |
|---|---|
| **Browser** | Chrome or Edge on a computer with Bluetooth. Not Firefox or Safari, and not iPhone or iPad. |
| **Smart trainers** | Trainers with the Bluetooth standard FTMS, or with the Zwift protocol for virtual shifting. |
| **Wahoo KICKR CORE (original)** | Through the Zwift protocol or FTMS, depending on its firmware. |
| **Is the resistance controlled?** | The start screen and the status line show it: connected, receiving power, and controlling the resistance. |
| **Power-only trainers and power meters** | You get speed from your watts, but the resistance does not follow the gradient. |
| **Shifting** | Arrow keys, Zwift Ride controllers, or the ordinary gears on your bike (choose it under “Gears”). |
| **Heart rate** | Any strap with the standard Bluetooth heart-rate service. |

The table shows what the simulator is built for.

- **Tested on real equipment** (Chrome on Windows): the original Wahoo KICKR CORE, Zwift Ride controllers, a Bluetooth heart-rate strap, upload to Strava, and reconnecting by itself after the trainer lost power.
- **Should work, but not tested yet:** other trainers with FTMS, power-only trainers and power meters, the ordinary gears on your bike, and fetching best times from Strava.

Please [tell us how yours works](https://github.com/pthorsen26/oslo-dawn-patrol-sim/issues/new/choose).

## Status: beta

Known limits:

- Most testing has been done with simulated devices, plus a few real rides. Edge, macOS and other trainers than the one above have had little or no testing.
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
