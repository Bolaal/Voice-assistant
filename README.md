# Voice Assistant (Adam 1.0)

A Python-based voice assistant that combines speech recognition, text-to-speech, and AI-powered responses using Google's Gemini AI model.

## Features

### Core Functionality
- **Voice Recognition**: Converts speech to text using Google Speech Recognition
- **Text-to-Speech**: Responds with natural voice using pyttsx3
- **AI-Powered Responses**: Uses Google Gemini 1.5 Flash for intelligent conversations
- **Personalized Greetings**: Time-based greetings (Morning/Afternoon/Evening)
- **Custom Naming**: Allows users to set their preferred name and assistant name

### Built-in Commands
- **Wikipedia Search**: Search and get summaries from Wikipedia
- **Web Navigation**: 
  - Open YouTube
  - Open Google
  - Open Stack Overflow
- **Entertainment**: Python programming jokes
- **Personal Interaction**: 
  - How are you conversations
  - Name management
  - Identity questions
- **General Search**: Search/play any query on the web

## Prerequisites

### Required Python Packages
```bash
pip install google-generativeai
pip install pyttsx3
pip install SpeechRecognition
pip install wikipedia
pip install pyjokes
```

### System Requirements
- **Microphone**: For voice input
- **Speakers/Headphones**: For voice output
- **Internet Connection**: For AI responses and web searches
- **Google API Key**: For Gemini AI integration

## Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd Voice-assistant
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up Google API Key**:
   - Get your API key from [Google AI Studio](https://makersuite.google.com/)
   - Replace the empty string in line 13:
     ```python
     GOOGLE_API_KEY = "your_api_key_here"
     ```

4. **Run the assistant**:
   ```bash
   python va2.0.py
   ```

## Usage

1. **Start the application**: Run `python va2.0.py`
2. **Initial Setup**: The assistant will greet you and ask for your name
3. **Voice Commands**: Speak clearly after hearing "Listening..."
4. **Exit**: Say "exit" to close the application

### Sample Commands
- "Wikipedia artificial intelligence"
- "Open YouTube"
- "Open Google"
- "How are you?"
- "What's your name?"
- "Tell me a Python joke"
- "Search machine learning"
- "Who made you?"
- "Exit"

## Configuration

### AI Model Settings
The assistant uses Google Gemini 1.5 Flash with the following configuration:
- **Temperature**: 0.7 (balanced creativity)
- **Top P**: 1 (full vocabulary)
- **Top K**: 1 (focused responses)
- **Max Output Tokens**: 100 (concise responses)

### Voice Settings
- **Speech Recognition**: Google Speech Recognition (English-India)
- **Text-to-Speech**: System default voice via pyttsx3
- **Pause Threshold**: 1 second for speech detection

## Project Structure

```
Voice-assistant/
├── va2.0.py          # Main application file
└── README.md         # Project documentation
```

## Troubleshooting

### Common Issues

1. **Microphone not detected**:
   - Check microphone permissions
   - Ensure microphone is properly connected
   - Test microphone with other applications

2. **Speech recognition errors**:
   - Speak clearly and at moderate pace
   - Ensure minimal background noise
   - Check internet connection

3. **API errors**:
   - Verify Google API key is valid
   - Check API quotas and limits
   - Ensure internet connectivity

4. **Import errors**:
   - Install all required packages
   - Check Python version compatibility
   - Use virtual environment if needed

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## Future Enhancements

- [ ] Add weather information
- [ ] Implement reminder/alarm functionality
- [ ] Add email sending capabilities
- [ ] Integrate calendar management
- [ ] Support for multiple languages
- [ ] GUI interface
- [ ] Voice command customization

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

Created by Belal as a minor project.

## Acknowledgments

- Google Generative AI for intelligent responses
- Python community for excellent libraries
- Contributors and testers

---

**Note**: Remember to keep your API keys secure and never commit them to public repositories. Consider using environment variables for production deployment.