# Ollie

[Try Ollie in English](https://ollie-try.dochsuri-remoteswitch.workers.dev/en/) · [All projects](../README.md)

I built Ollie for people who want to start with one small action. The app combines short workouts with a meal photo diary and supports English and Korean.

## A check-in before a workout

Open the demo and choose **Still in bed**. Compare that path with **I’m up!** The opening question lets someone choose a starting point before committing to a routine.

In the workout app, MediaPipe tracks movement on the device so Ollie can count squats and offer form cues without uploading workout video.

## A range for a meal

Open the food diary and look at the pasta example. A photo shows the ingredients on the plate, but the amount of oil and the serving weight can be hard to judge. Ollie displays an estimated range and lets the user correct the portion before saving a meal in the app.

The web preview demonstrates the check-in and meal experience. The workout tracking described above runs in the app.

**Built with** TypeScript, MediaPipe, and Cloudflare Workers AI.
