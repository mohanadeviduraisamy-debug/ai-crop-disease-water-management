# AI Crop Disease Detection and Water Management System

Prototype for the Adaptics Open Innovation Hackathon 2026 (Round 1).
Author: Mohanadevi D

An intelligent mobile app concept for farmers with limited agricultural knowledge. A farmer registers (name, Patta number, location, soil type, crop) and gets:

- Crop suggestions for their soil and season
- A daily irrigation plan in litres, adjusted for temperature and rain
- A leaf photo check for crop disease, with symptoms, causes, treatment and prevention
- Where to buy the medicine
- Spoken guidance in English or Tamil

## Run it

Open index.html in a browser. No install or build step.

## What is real and what is simulated

This is a front-end prototype.

- Irrigation: real calculation. Daily crop need (mm) x 4,047 litres per mm per acre x acres, adjusted for heat and rain.
- Crop suggestions: a small rule table by soil and season, not agronomy data.
- Disease check: simulated. The result is chosen from the sample leaf or the registered crop. The photo is not analysed.
- Weather and shop list: sample data.

## Planned build

- Image model: CNN (TensorFlow Lite) trained on the PlantVillage dataset
- Weather: live weather API
- Voice: speech-to-text and text-to-speech in regional languages
- Backend: Python and FastAPI, Firebase for farmer profiles
