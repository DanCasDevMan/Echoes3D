# Echoes 3D

A pitch-black 3D game played by echolocation. Every echo sends out a wave of sound that lights up the surfaces and bodies it reaches, and it also tells everyone where you are.

**Play:** https://dancasdevman.github.io/Echoes3D/

## Modes

- **Free roam:** walk the test range alone or with friends.
- **Dark shooter:** free-for-all, one shot kills. Every echo and every gunshot gives your position away. First to 10 kills wins.
- **Hide and seek:** hiders get 20 seconds to hide while the seeker counts in the dark, then the seeker has 2 minutes to tag everyone. Hiders standing perfectly still barely reflect an echo.
- **The Blind One:** survivors restore three generators and escape while a blind creature hunts every sound.

Every mode works solo against bots (Easy, Normal or Hard) or online with friends. Online with friends it's only people: no bots are added, and a random player is the seeker or creature unless the host picks one. If you host a room and nobody joins, bots fill in as they do solo.

## Playing with friends

1. One player opens the game, picks **Host online** and presses **Copy invite link** (or shares the 5-letter room code).
2. Friends open the link and join straight in, or pick **Join online**, type the code and press **Join**.
3. The host chooses the mode and who plays the seeker or creature, then presses **Start for everyone**.

Online play is peer-to-peer: the host's browser runs the game and the bots, and friends connect directly to it through [PeerJS](https://peerjs.com)'s free public matchmaking server. No accounts or game servers are needed. If two players can't connect, it's usually a strict network (some office, school or mobile networks block direct connections). Try a home connection or a phone hotspot.

## Phones and tablets

The game works on touch screens too. It fills the screen and switches to touch controls automatically: put your left thumb down anywhere on the left side to move (push further to run), drag with your right thumb to look, and use the buttons for Echo, Jump, Shoot, Repair and Walk. Landscape gives the widest view.

## Controls

| Key | Action |
| --- | --- |
| WASD | Run (footsteps make noise) |
| Hold C | Walk, almost silently |
| Space | Jump |
| Shift | Echo |
| Left click | Shoot (shooter) or echo (other modes) |
| Hold E | Repair a generator (The Blind One) |
| V | Switch between third and first person |
| M | Menu |

## Running it locally

It's a static site with no build step. Serve the folder with any static server, for example:

```
python3 -m http.server 8000
```

and open http://localhost:8000. To test online play without the public matchmaking server, run a local [PeerJS server](https://github.com/peers/peerjs-server) on port 9000 and open `http://localhost:8000/?peerhost=127.0.0.1:9000` in two browser windows.

## Credits

- Character: X Bot and its animations from [Adobe Mixamo](https://www.mixamo.com), via the [three.js](https://threejs.org) examples. Check Mixamo's terms before redistributing the model on its own.
- Rendering: [three.js](https://threejs.org) r128. Networking: [PeerJS](https://peerjs.com).
