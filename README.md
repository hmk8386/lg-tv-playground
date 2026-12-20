# LG TV Playground

A small collection of experiments for controlling LG webOS TVs over a local network.

`lg-tv-playground` provides a lightweight web-based remote control and a command-line notification tool, built with Node.js and [`lgtv2`](https://www.npmjs.com/package/lgtv2).

> **Project status:** Experimental and currently inactive. This repository is a personal playground, not a production-ready application.

## Features

### Web Remote

Control your LG webOS TV from a browser on your computer or another device on the same network.

- **Remote control** - D-pad navigation, OK, Back, Home, Menu, Info, and other remote keys.
- **Volume** - Volume up/down, mute, and volume status.
- **Media controls** - Play, pause, stop, and rewind.
- **App management** - Browse installed apps and launch them.
- **Input switching** - Discover and switch between available HDMI and other inputs.
- **Power controls** - Check power status, turn off the TV, and send Wake-on-LAN packets.
- **Browser integration** - Open the remote control interface directly on the TV.

### Toast Notifications

Send custom toast messages directly to your TV from the command line.

- Connect to a TV over the local network.
- Enter a custom message interactively.
- Save and reuse the TV's IP address.

## Getting Started

### Requirements

- [Node.js](https://nodejs.org/) 18 or later
- An LG TV running webOS
- A computer and TV connected to the same local network

### Installation

Clone the repository:

```bash
git clone https://github.com/hmk8386/lg-tv-playground.git
cd lg-tv-playground
```

Install dependencies:

```bash
npm install
```

### Run the Web Remote

Start the server:

```bash
npm start
```

Open the interface:

- **On your computer:** http://localhost:8787
- **On another device:** `http://<YOUR_PC_IP>:8787`

Enter your TV's IP address and select **Connect**.

On the first connection, a pairing request may appear on your TV. Accept it to authorize the connection.

### Send a Toast Notification

Run:

```bash
node notify.js
```

Follow the prompts to enter your TV's IP address and notification message.

The TV address is saved locally in `tv-ip.txt` for subsequent use.

## API Reference

The web remote exposes a small HTTP API on port `8787`.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/status` | Get connection, volume, and power status |
| `POST` | `/api/connect` | Connect to a TV |
| `POST` | `/api/key` | Send a remote control key |
| `POST` | `/api/action` | Execute a supported action |
| `POST` | `/api/launch` | Launch an installed application |
| `POST` | `/api/input` | Switch TV input |

### Examples

Connect to a TV:

```http
POST /api/connect
Content-Type: application/json

{
  "host": "192.168.1.100"
}
```

Send a remote key:

```http
POST /api/key
Content-Type: application/json

{
  "key": "HOME"
}
```

Execute an action:

```http
POST /api/action
Content-Type: application/json

{
  "action": "off"
}
```

Supported actions include:

`volume`, `mute`, `apps`, `inputs`, `power`, `off`, `wake`, `youtube`, and `browser`.

## Project Structure

```text
lg-tv-playground/
├── notify.js          # CLI toast notification tool
├── remote.js          # Express server and web remote interface
├── package.json       # Project metadata and dependencies
├── package-lock.json  # Dependency lockfile
├── .gitignore
└── README.md
```

## How It Works

The project uses [`lgtv2`](https://www.npmjs.com/package/lgtv2) to communicate with LG webOS TVs over the local network.

The remote interface is served by an Express server. Browser interactions are sent to the server through HTTP endpoints, which translate them into webOS commands using the TV's SmartShare/SSAP interfaces.

Wake-on-LAN is handled separately from normal webOS remote commands. Turning the TV off and waking it up use different mechanisms.

## Limitations

- Compatibility depends on the TV model and webOS version.
- Some commands may not be available on every TV.
- Initial pairing requires confirmation on the TV.
- Wake-on-LAN depends on network configuration and TV standby settings.
- The project has not been extensively tested across different TV models.

## Security

This project is designed for trusted local networks.

The Express server listens on all network interfaces and does not implement authentication. Anyone who can access the server may be able to issue TV control commands.

Do not expose port `8787` directly to the public internet.

## Dependencies

- [lgtv2](https://www.npmjs.com/package/lgtv2) - LG webOS TV communication.
- [Express](https://expressjs.com/) - HTTP server for the web remote.

## License

This project is licensed under the [MIT License](LICENSE).

---

Made for experimenting with LG webOS TVs.
