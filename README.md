<p align="center"><a href="https://kamran4588.github.io/coffee-run/"><img src="images/logo.png" alt="Coffee Run" width="380"></a></p>

<h2 align="center"><a href="https://kamran4588.github.io/coffee-run/">Visit the website</a></h2>

<p align="center"><b>Five floors. One lunch break. Do not get caught.</b></p>

[![Trailer preview: Pixel sneaks out, crosses the city, grabs a coffee and runs from the whole office](images/trailer-preview.webp)](video/trailer.mp4)

<p align="center"><a href="video/trailer.mp4">Full trailer, 1:52</a> · <a href="video/teaser.mp4">Teaser, 0:32</a></p>

Coffee Run is a 3D stealth game that runs in your browser, on a computer or a phone. You are a designer on the fifth floor. Your deck is due, your director is hovering, and you want a coffee. Sneak out, buy lunch in the city, and get back to your desk before anyone notices.

The website has the game, every floor and task, the controls, the characters and both videos.

## The way out

The whole round trip runs on one 18-minute clock. Each floor has its own job to finish before the next door opens.

| Floor | What you have to do |
|---|---|
| **5. Design studio** | Finish the client logo, start a fake render, and borrow the badge from the director's glass office |
| **4. UX lab** | Collect three research notes and solve the wireframe lock |
| **3. Product workshop** | Build Placeholder Pete, a decoy designer, and seat him at an empty workstation |
| **2. Print and communication** | Match the brand colour, then print a forged gate pass on a very loud printer |
| **1. Motion studio and lobby** | Slip past the security cameras and swipe out at the turnstile |
| **The city** | Cross the road, pour the perfect coffee and choose your lunch |

Then do it all in reverse. Patrols are faster on the way up, and the coffee spills if you sprint, jump or get caught.

![Pixel hides from a coworker in the studio](images/scene-1-stealth.jpg)

| | |
|---|---|
| ![The city street](images/scene-2-city.jpg) | ![The chase back through the office](images/scene-3-chase.jpg) |
| ![The design studio on floor 5](images/floor-5.jpg) | ![The product workshop on floor 3](images/floor-3.jpg) |

## Pick your designer

| | | | |
|:---:|:---:|:---:|:---:|
| ![Pixel](images/pixel.jpg) | ![Forma](images/forma.jpg) | ![Kern](images/kern.jpg) | ![Tween](images/tween.jpg) |
| **Pixel**<br>UI/UX designer | **Forma**<br>Product designer | **Kern**<br>Communication designer | **Tween**<br>Motion designer |
| Sees every patrol route on the floor | Throws gadgets that lure people from further away | Talks their way out of being caught, once per floor | Moves 15% faster and makes half the noise |

## Controls

| Action | Computer | Phone or tablet |
|---|---|---|
| Move | W A S D | Drag on the left side |
| Look | Mouse | Drag on the right side |
| Sprint | Shift | Run |
| Crouch | C | Crouch |
| Jump or vault | Space | Jump |
| Use, hide, pretend to work | E | Use |
| Look busy with your laptop | F | Laptop |
| Throw a distraction | Q | Throw |
| Answer, delay or delegate a message | 1 2 3 | Tap the reply |
| Restart the floor | R | Pause, then Restart floor |

## Run it on your own computer

Browsers block the game if you open `index.html` by double-clicking. Download this repository, open a terminal in its folder, and run:

```
python -m http.server 8000
```

Then open `http://localhost:8000`.

## What is in this repository

| Folder or file | What it is |
|---|---|
| `index.html`, `styles.css` | The website |
| `play/` | The finished game that the website opens |
| `images/`, `video/`, `fonts/` | Pictures, the trailer and teaser, and lettering |
| `licenses/` | Licences of the open-source parts |

## References and credits

- [Three.js](https://threejs.org) draws the 3D graphics (MIT licence)
- [Rapier](https://rapier.rs) runs the physics (Apache 2.0 licence)
- [Lilita One](https://fonts.google.com/specimen/Lilita+One) and [Figtree](https://fonts.google.com/specimen/Figtree) are the typefaces (SIL Open Font License)
- The characters, rooms and city are modelled in code
- Built with [Claude Code](https://claude.com/claude-code)
