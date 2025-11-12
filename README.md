# Polyglot-Speaker-Multilingual-TTS

# Polyglot Speaker

Translate English text into multiple languages and generate audio files for each using gTTS and deep-translator.

## Features
- Translates your input to Spanish, Arabic, Tamil, and Telugu
- Synthesizes natural-sounding speech for each translation
- Plays audio files directly in Jupyter/Colab

## Tech Stack
Python, gTTS, deep-translator, IPython.display

## Quick Start
1. Install dependencies:
   ```python
   !pip install gTTS deep-translator
   ```
2. Run your Colab/Jupyter notebook with the provided code snippet
3. Enter custom text and listen to the results

## Example Usage
```python
from gtts import gTTS
from deep_translator import GoogleTranslator
from IPython.display import Audio, display

text_en = "Heyy, Let's play cricket today."
languages = {
    "English": ("en", text_en),
    "Spanish": ("es", None),
    "Arabic": ("ar", None),
    "Tamil": ("ta", None),
    "Telugu":("te", None)
}
for lang in ["Spanish", "Arabic", "Tamil", "Telugu"]:
    translated = GoogleTranslator(source='en', target=languages[lang][0]).translate(text_en)
    languages[lang] = (languages[lang][0], translated)
for lang_name, (lang_code, translated_text) in languages.items():
    print(f"\n🔊 {lang_name} Audio")
    print(f"📝 Text: {translated_text}")
    tts = gTTS(text=translated_text, lang=lang_code)
    filename = f"{lang_code}_translated.mp3"
    tts.save(filename)
    display(Audio(filename))
```

