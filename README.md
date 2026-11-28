# kisan-bol
Voice-first AI assistant for small farmers in India. Speak in Kannada, Hindi, Telugu or English to get mandi prices, rain alerts and crop problem advice, with spoken replies and yes/no confirmation so it never guesses.
# Kisan Bol 🌾

**A voice-first assistant for small farmers in India.**

Kisan Bol is built for small and marginal farmers who can speak well but find reading and typing difficult. A farmer taps one big microphone button and asks in their own language, for example *"aaj tamatar ka rate kya hai"*. The app repeats what it understood, asks for a yes or no, and then answers by voice and in large text.

**Live demo:** https://hydrapradeep.github.io/kisan-bol/

## The problem

Farmers make costly decisions every day: when to harvest, where to sell, what to spray on a sick plant. The information exists, but it sits in apps and websites that need reading and typing. So many farmers depend on middlemen and guesswork, and one wrong day of selling can cost thousands of rupees.

## Features

- **Voice first:** one big mic button, no typing needed
- **4 languages:** Kannada, Hindi, Telugu and English
- **Mandi prices:** prices from nearby markets, with the best place to sell
- **Weather alerts:** for example, a rain warning before harvest
- **Crop problem advice:** simple, low-cost first steps, and when to meet an agriculture officer
- **Spoken replies:** every answer is read aloud and shown in large text, with a "hear again" button

## Built for real conditions

- **Mixed languages:** understands speech like Kannada with English words such as "rate" or "mandi"
- **Confirm before answering:** if it is not sure, it repeats back what it heard (for example, "You asked: tomato price. Is that right?") and waits for yes or no, instead of guessing
- **Fallback buttons:** after two failed attempts, it asks the farmer to speak slowly and shows big Price, Weather and Crop problem buttons
- **Mic problems:** friendly message in the farmer's language if the microphone is denied or not supported
- **Offline:** keeps the last answer so the farmer can listen again

## How to run

1. Download or clone this repository.
2. Open `index.html` in Google Chrome (phone or laptop).
3. Allow microphone access when asked.
4. Choose a language and tap the mic.

For the most reliable microphone behaviour, use the live demo link above or host the file on any https site such as GitHub Pages or Netlify.

**Try these:** "tomato rate", "onion price", "weather", "spots on leaves". If you have no microphone, type into the small box at the bottom of the page and press Enter.

## Tech

- HTML, CSS and JavaScript (single file, no build step)
- Web Speech API for speech recognition and text-to-speech

## Project structure

```
kisan-bol/
├── index.html   # the whole app
└── README.md
```

## Limitations

This is a prototype.

- Prices, weather and crop advice are **demo data**
- Yes and no confirmation uses buttons, not voice
- Speech recognition and spoken replies depend on the browser and the voices installed on the phone. Kannada and Telugu support varies by device.

## Future plans

- Live mandi prices and local weather from official sources
- Plant disease detection from a photo while the farmer speaks
- A missed-call number so basic phones can use it
- More languages and local dialects
- Voice yes and no confirmation
- Better noise handling for fields and markets

## Author

**Pradeep Rathod**
GitHub: [@Hydrapradeep](https://github.com/Hydrapradeep)
