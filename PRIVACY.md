# Privacy

The simulator is one web page. It has no server of its own, no user accounts, no cookies, no advertising and no statistics about visitors.

## What is stored, and where

All of this is stored only in your browser, on your computer (in the browser's "local storage"):

- settings: weight, bike and gear, riding position, FTP and the other choices in the menu
- your best times
- places you have reported, with small pictures of the 3D world
- a copy of the ride you are on, so that it can be saved if the browser closes: time, pauses, position on the route, speed, power, cadence and heart rate
- if you connect Strava: your Client ID, Client Secret, access keys, your first name on Strava, and what you gave access to

Earlier rides that you load (FIT, GPX or TCX) are read in the browser. The file is not kept and not sent anywhere; only the best times found in it are stored.

The storage belongs to the address `pthorsen26.github.io`. Other pages published under that same address could technically read it. Anyone who uses the same browser profile on your computer can also see it.

**To delete everything,** clear the site data for `pthorsen26.github.io` in the browser settings. To delete only the Strava keys, open **Strava** in the menu, press **Change** and then **Disconnect**.

## What leaves your computer

- **Strava**, only if you connect it yourself. Connecting asks Strava for one permission: to upload rides. The first time you press **Fetch best times from Strava**, the simulator asks for one more: to read your own segment times. It then sends the rides you upload, and requests for your best times when you press the button. You can do without Strava: every ride can be saved as a FIT file on your computer. The simulator contacts no other service while you use it.
- **GitHub**, only if you press **Send on GitHub**. The text is then in the address of the page that opens, so GitHub gets it at once, and it becomes public when you submit it. The simulator shows exactly what will be in it first: the text, the place, the mode and camera, the version, your browser and system, the graphics card, the image quality and the frame rate. It contains no weight, power, heart rate, Strava information or device names.
- **Reports you save as a file, and the list of reported places,** leave your computer only if you give the file to someone. A general report holds the same text as a report sent on GitHub. A file with reported places holds the places, your texts, the pictures, and the time and speed when you marked each place.
- **Bluetooth:** the simulator sends the gradient, the gear and, with the Zwift protocol, your weight and the weight of the bike to your trainer.

## The web host

The page is hosted by GitHub Pages. GitHub can log the network address (IP) of visitors for security. See [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). The author does not get this information.

## Questions

Open an [issue on GitHub](https://github.com/pthorsen26/oslo-dawn-patrol-sim/issues/new/choose). Issues are public, so do not write anything private there.
