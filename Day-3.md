## 📅 Day 3 - Text-to-Speech with ESP32

### 🎯 Objective
To implement basic **Text-to-Speech (TTS)** functionality using the **ESP32**, which will later be used to vocalize translated sign language gestures.

### 🧪 What We Did
- Set up the **ESP32** with a speaker and tested simple TTS output.
- Used the **ESP32's DAC (Digital-to-Analog Converter)** to generate audio signals.
- Integrated a basic TTS library to convert predefined text strings into speech.
- Played test phrases successfully through the speaker (e.g., "Hello", "How are you?").

### 📝 Notes
- Audio clarity was decent for basic phrases.
- Latency was minimal, making it suitable for real-time applications.
- Next challenge: dynamically converting gesture data to speech output.

### 🛠 Next Steps
- Connect sensor input with the TTS output flow.
- Explore improved TTS libraries or external modules for better voice quality.
