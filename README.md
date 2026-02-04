# Page Reader - OCR & Text-to-Speech

Upload any page (image or PDF), extract text using OCR, and hear it read aloud line-by-line with character voices.

## Features

- 📷 **Upload any page**: Supports images (PNG, JPG, WEBP) and PDFs
- 🔍 **OCR extraction**: Powered by Tesseract.js for accurate text recognition
- 🎭 **Character voices**: Professional Google Cloud TTS voices or free built-in browser voices
- ⏩ **Line-by-line reading**: Text is highlighted as it's spoken
- 🎚️ **Speed control**: Adjust reading speed from 0.5x to 2x
- 🌐 **Web Speech API fallback**: Works without any API key using built-in voices

## How to Use

1. **Upload**: Drag & drop an image or PDF, or click to browse
2. **Scan**: Click "Scan Text (OCR)" to extract text
3. **Configure**:
   - Add your Google Cloud TTS API key for professional voices (optional)
   - Select a character voice
   - Adjust reading speed
4. **Listen**: Click "Read Aloud" to hear it recited line-by-line

## Google Cloud TTS Setup (Optional)

For professional character voices, get a free Google Cloud TTS API key:

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing
3. Enable the "Text-to-Speech API"
4. Create credentials > API key
5. Paste the key in the app

**Note**: Without an API key, the app uses browser's built-in voices (still works great!)

## Hosted Version

🌐 **https://mahi-alt-14.github.io/page-reader/**

## Local Setup

```bash
git clone https://github.com/mahi-alt-14/page-reader.git
cd page-reader
# index.html is ready to use!
# Open in browser or serve with any web server
```

## Tech Stack

- **Frontend**: HTML5 + Tailwind CSS
- **OCR**: Tesseract.js (runs in browser)
- **PDF Processing**: PDF.js
- **Text-to-Speech**: Google Cloud TTS API + Web Speech API
- **No backend needed**: Everything runs client-side

## License

MIT
