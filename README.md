# Duo Booth

A simple, browser-based remote photobooth that lets two people in different locations capture photos together in real time.

🌐 **Live Demo:** https://euphonious-travesseiro-296336.netlify.app/

## Features

- **4-Digit Room Code:** Create and join private photo sessions.
- **Live Video:** Connect two cameras using WebRTC.
- **Synchronized Photos:** Capture four photos together.
- **Custom Frames:** Choose from multiple photo strip designs.
- **Filters:** Apply different visual effects.
- **Stickers:** Customize photo strips with draggable stickers.
- **Download:** Export your final photo strip as a PNG.
- **Cross-Platform:** Supports desktop and mobile browsers, including iOS Safari.

## Technologies Used

- HTML5
- CSS3
- JavaScript
- WebRTC
- PeerJS
- HTML5 Canvas

## Project Structure

This project is built entirely within a single HTML file.

```text
duo-booth/
└── index.html
```

The HTML file contains the complete structure, styling, and JavaScript functionality. No frontend frameworks or custom backend are required.

## How to Use

1. Open the [Duo Booth website](https://euphonious-travesseiro-296336.netlify.app/).
2. Click **Create Booth** to generate a 4-digit code.
3. Share the website link and code with your friend.
4. Your friend opens the same website and joins using the code.
5. Allow camera access on both devices.
6. Capture four photos together.
7. Customize your photo strip and download it.

## Deployment

The project is deployed using **Netlify** and can be accessed through its public HTTPS link.

## Requirements

- Internet connection on both devices.
- Camera permissions enabled.
- A modern browser with WebRTC support.
- HTTPS access for camera functionality.

**Note:** PeerJS is used for connection setup, while WebRTC handles peer-to-peer video communication. Connection availability may depend on network restrictions.

## License

Open-source project. Add a LICENSE file if distributing under a specific license.
