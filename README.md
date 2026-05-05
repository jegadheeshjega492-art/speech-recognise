# speech-recognise
"""
=====================================================
SPEECH RECOGNITION SYSTEM USING PYTHON
=====================================================
This program converts human speech into text
using a microphone and AI-based speech recognition.

Components:
1. Audio Capture
2. Speech Recognition Engine
3. Text Output
=====================================================
"""

import speech_recognition as sr

# ---------------------------------
# SPEECH RECOGNITION FUNCTION
# ---------------------------------

def recognize_speech():
    """
    Captures voice input from microphone
    and converts it to text
    """
    recognizer = sr.Recognizer()

    with sr.Microphone() as source:
        print("\n🎤 Speak now...")
        recognizer.adjust_for_ambient_noise(source)
        audio = recognizer.listen(source)

    try:
        text = recognizer.recognize_google(audio)
        print("\n📝 Recognized Text:")
        print(text)

    except sr.UnknownValueError:
        print("\n❌ Could not understand the audio")

    except sr.RequestError:
        print("\n❌ Speech recognition service unavailable")

# ---------------------------------
# MAIN PROGRAM
# ---------------------------------

def main():
    print("==============================")
    print(" 🎤 SPEECH RECOGNITION SYSTEM ")
    print("==============================")

    recognize_speech()

# ---------------------------------
# PROGRAM ENTRY POINT
# ---------------------------------

if __name__ == "__main__":
    main()
