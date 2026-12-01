# Lab 3: Seeing Is Believing

- [Introduction](#introduction)
- [Prelab: Getting Comfortable with DonkeyCar](#prelab-getting-comfortable-with-donkeycar)
- [Part I: Computer Vision Autopilot](#part-i-computer-vision-autopilot)
- [Part II: Deep Learning Autopilot](#part-ii-deep-learning-autopilot)
- [Part III: Parking State Checkpoint](#part-iii-parking-state-checkpoint)
- [Conclusion](#conclusion)
- [Where This Goes](#where-this-goes)

---

## Introduction

Welcome to Lab 3! By the end of this lab, your car will drive itself around the track — no joystick, no manual control. This is the lab where everything from Lab 1 (your repo, your Pi) and Lab 2 (your motors, your manual drive) comes together into an actual autonomous vehicle.

This lab is also your first real audition for **Track 1 — Perception** in the capstone. If you find yourself enjoying this lab the most — turning camera frames into decisions — that's a strong signal Track 1 is where you'll want to land in spring.

As always: the entire Internet, ChatGPT, and both leads are available to you. Use them. Just make sure you can explain what you build — see `CONTRIBUTING.md` for the full AI policy.

---

## Prelab: Getting Comfortable with DonkeyCar

Before building anything autonomous, get comfortable with the tools that make it possible.

1. SSH into your Raspberry Pi and make sure your manual drive setup from Lab 2 still works (`python3 manage.py drive`).
2. Record a short manual driving session — at least 2–3 laps around the track using the joystick UI. The DonkeyCar software automatically logs camera frames + your steering/throttle inputs as you drive. This is your training data.
3. Open the recorded data folder (`data/` inside your car's directory) and look at a few of the saved images and their corresponding JSON records. Answer for yourself:
   - What does each image look like?
   - What values are being recorded alongside each image?
   - How many frames did 2–3 laps produce?
4. Read through `docs.donkeycar.com/guide/train_autopilot/` once, end to end, before touching code. You don't need to understand every line yet — just get a sense of the overall shape: record data → train a model → deploy the model.

You don't need to submit anything for the prelab — it exists so Parts I and II below don't feel like a cold start.

---

## Part I: Computer Vision Autopilot

Build a CV-based autopilot using classical computer vision — no neural network yet.

1. Use the guidance from the end of Lecture 3 along with [docs.donkeycar.com/guide/computer_vision/computer_vision/](https://docs.donkeycar.com/guide/computer_vision/computer_vision/) to construct a line-following autopilot.
2. Your car should be able to detect the track boundary (line, lane edge, or similar) from the camera feed and adjust steering accordingly, without a trained model.

This section is intentionally light on step-by-step instructions — this is genuinely unscaffolded territory, and you're meant to figure out a good chunk of it yourselves. If you get stuck, that's normal — reach out.

**Success criterion:** the car completes at least one full lap autonomously using the CV autopilot, without manual correction.

### Check-offs

1. Upload your CV autopilot code to your team's repository using a pull request.
2. Take a video of the car completing a lap autonomously. Send it in Discord.

---

## Part II: Deep Learning Autopilot

Now build the same capability using a trained CNN (behavioral cloning) instead of hand-coded CV logic.

1. Use the guidance from the end of Lecture 3 along with [docs.donkeycar.com/guide/train_autopilot/](https://docs.donkeycar.com/guide/train_autopilot/) to train a deep learning autopilot.
2. Use the data you recorded in the prelab (record more if you need a larger dataset — more varied driving generally helps).
3. Train the model, then deploy it to the car using the DonkeyCar UI's autopilot mode.

Like Part I, this section stays light on hand-holding on purpose — you have enough context from lecture and the prelab to figure out what each step requires. As long as you have a general understanding of how things work, you should be able to grasp what each instruction means and why it's there.

**Success criterion:** the car completes at least one full lap autonomously using the trained model, without manual correction.

### Check-offs

1. Upload your training notebook/script and final model weights to your team's repository using a pull request.
2. Take a video of the car completing a lap autonomously using the trained model. Send it in Discord.

You've now got a working Donkey Racer — one autopilot from Part I or II is enough to move on. Part III below is the last required piece of this lab.

---

## Part III: Parking State Checkpoint

**This part is required, regardless of which capstone track you're aiming for.** Every track in the capstone — Perception, RL Agent, ROS Integration, Fleet Networking — eventually has to read or reason about a `/parking/state` output. This checkpoint is everyone's first hands-on exposure to what that actually looks like, not just a Track 1 exercise.

In the capstone, a perception node doesn't just say "steer left." It looks at a camera frame and reports a **parking state** — a small, structured summary of what the car sees. You're going to build a first version of that, using whatever autopilot you got working in Part I or II.

1. Pick 2–3 zones on (or near) your track and mark them as mock "parking slots" with tape — they don't need to be a real parking lot, just distinguishable regions.
2. Using your existing CV or CNN pipeline, write a small additional function that outputs, for each camera frame:
   - Which slot (if any) is currently visible — `0`, `1`, `2`, or `-1` for none
   - Whether the car appears roughly centered on that slot — `left`, `center`, or `right`
3. Print this output to the terminal in real time as the car drives past the marked zones. It doesn't need to be perfectly accurate — the goal is a working first pass at slot detection, not a finished perception system.

This is intentionally scoped small. A correct, simple version of this checkpoint is worth more than an ambitious, broken one.

### Check-offs

1. Upload your slot-detection code to your team's submission folder.
2. Take a short video of the printed output changing as the car drives past your marked zones. Send it in Discord.

---

## Conclusion

Congratulations! You've completed this lab and brought great honor and glory to your team and to Donkey Racers as a whole. Message both leads so we can schedule time to go over your work, ask a few questions to check understanding, and award the points you've earned. Once again — congratulations, we couldn't be prouder of you!

---

## Where This Goes

Parts I and II are the foundation of **Track 1 — Perception** in the capstone: the camera pipeline you built here is the same one `cv_state_node` extends. Part III is required for everyone because every track touches `/parking/state` in some way — see `capstone/INTERFACES.md` once capstone kicks off in spring. If Part III was your favorite part of this lab, Track 1 is worth strongly considering — but understanding this output matters no matter which track you choose.
