---
title: "Your Hands as a Mouse: A Pose Pointer for the Browser"
description: "A short, honest look at turning a webcam into game input with MediaPipe Pose Landmarker, and the small rules that make a shaky guess feel like a calm pointer."
publishDate: "2026-12-19"
tags: ["mediapipe", "computer-vision", "typescript", "gamedev", "building"]
draft: false
pinned: false
---

> *“A camera doesn't see hands. It sees pixels, and everything else is a guess.”*

I'm building a webcam game where you play with your hands. No controller, no mouse, just a person in front of a laptop. Before any of the game could exist, I had to find out whether a browser could turn a body into a pointer steady enough to aim with.

<img src="/images/pose-pointer-kit-demo.gif" alt="pose-pointer-kit demo: the mouse-driven right wrist holding a ring until it fills" width="1200" height="720" loading="lazy" decoding="async" style="display: block; margin: 0 auto" />

<div style="text-align: center">

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="18" height="18" fill="currentColor" aria-hidden="true" style="display: inline; vertical-align: text-bottom"><path d="M12 2A10 10 0 0 0 2 12c0 4.42 2.87 8.17 6.84 9.5c.5.08.66-.23.66-.5v-1.69c-2.77.6-3.36-1.34-3.36-1.34c-.46-1.16-1.11-1.47-1.11-1.47c-.91-.62.07-.6.07-.6c1 .07 1.53 1.03 1.53 1.03c.87 1.52 2.34 1.07 2.91.83c.09-.65.35-1.09.63-1.34c-2.22-.25-4.55-1.11-4.55-4.92c0-1.11.38-2 1.03-2.71c-.1-.25-.45-1.29.1-2.64c0 0 .84-.27 2.75 1.02c.79-.22 1.65-.33 2.5-.33s1.71.11 2.5.33c1.91-1.29 2.75-1.02 2.75-1.02c.55 1.35.2 2.39.1 2.64c.65.71 1.03 1.6 1.03 2.71c0 3.82-2.34 4.66-4.57 4.91c.36.31.69.92.69 1.85V21c0 .27.16.59.67.5C19.14 20.16 22 16.42 22 12A10 10 0 0 0 12 2"/></svg> https://github.com/StavrosKa/pose-pointer-kit

</div>

The answer became **pose-pointer-kit**, a small TypeScript kit that runs entirely on the device.

---

## 🎯 The Idea

The kit turns the person in front of the camera into pointers a game can use. I gave it three rules: the video never leaves the page, the mouse works too so I can test sitting down, and the game never knows which of the two it is talking to.

The third rule decided the design. Every input (camera, mouse or a recorded trace) has the same three methods: `start()`, `latest()` and `dispose()`. The mouse even pretends to be a person, with a fixed head and shoulders and the cursor as the right wrist. I can build a whole level with the mouse and only raise my hands at the end.

---

## 🧠 What the Model Actually Sees

The heavy lifting is done by Google's **MediaPipe Pose Landmarker**, the lite model, running as WebAssembly in the browser.

It works in two steps. A detector finds where the person is and cuts a box around them. A second model looks only inside that box and returns **33 points of the body**, always in the same order: 0 is the nose, 11 and 12 the shoulders, 15 the left wrist and 16 the right. Each point has a visibility score, which says how sure the model is that the point is really there.

In video mode it doesn't search the whole picture every frame. It reuses the box from the previous frame and runs the detector again only when it loses you. On my laptop's CPU one inference takes about 40 ms, and the kit caps it at 20 per second.

Three things surprised me.

- **Left and right are anatomical.** The model doesn't pick a side from where the hand sits in the picture. It learned it from the whole body: where the face points, which shoulder is which, how the arm joins it. "Left wrist" means *your* left wrist, which shows up on the right of the raw image.
- **One mirror is enough.** The kit flips the picture exactly once, in one function, so the screen behaves like a mirror. Raise your left hand and the blue dot moves on the left.
- **It still gets confused.** Turn your back or cross your arms and it can swap them. With two people in the frame it follows only one.

---

## ⚙ The Small Rules That Make It Calm

Raw landmarks jitter. Even when you hold still, a wrist moves a few pixels every frame, and most of my time went into the rules that sit around the model.

**A doubtful point is no point.** A wrist counts only if its visibility is at least 0.5 and it lies inside the frame. Otherwise the pointer is invalid, and its type has no position field, so no code can read a stale one. I tried both, and a pointer that disappears feels much better than one that freezes in place.

**Smooth the slow hand, not the fast one.** A plain average removes the shake but makes the pointer lag behind your hand. The One Euro filter (Casiez, Roussel and Vogel, 2012) adapts its cutoff to speed:

```
cutoff = minCutoff + beta × |speed|

slow hand  → low cutoff  → strong smoothing, no shake
fast hand  → high cutoff → almost no delay
```

The kit runs one filter per axis of each wrist and throws a filter away the moment tracking drops, so nothing from before a gap leaks into the next movement. In the demo you can switch it off: a thin ring shows the raw wrist and a solid dot the filtered one, and you see the shake come back straight away.

**Selection is time.** A hand in the air can't click, so you hold a wrist on a target for 1.5 seconds while a ring fills. Short slips are forgiven: 150 ms outside the target, or 300 ms of lost tracking. After a selection the hand is latched and has to leave the target before it can select it again.

**People step away.** With no valid hand for 0.3 s the game time holds. After a second, "Step back into view" appears, and once a hand is seen again for a second, play resumes with every target where it was. If the model itself stalls while the camera is still open, a stale-frame guard publishes an all-invalid frame after 500 ms, so the pointer drops instead of freezing on the last pose.

**The browser enforces privacy.** The model and its WebAssembly files are served from the page's own origin, and the page carries `Content-Security-Policy: connect-src 'self'`, so the browser refuses any request to another host.

---

## 🤖 What I'd Tell Another Builder

- **Start with the mouse.** With one interface for every input, I could build everything first and leave the camera for the end.
- **Invalid beats wrong.** Every time I let a stale or doubtful point through, the game felt broken. Dropping it felt fine.
- **Most of the feel comes from the rules.** MediaPipe gives a good guess. A few hundred lines of plain rules around it make that guess calm enough to play with.

:::tip
If your pointer feels jumpy, look at what you do with uncertain frames before you reach for a bigger model.
:::

Pose-pointer-kit is still young. The calibration, reach and head-view modules are in the kit but not yet in the demo, and I still need to see how calm it feels in someone else's living room.
