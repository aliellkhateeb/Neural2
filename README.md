
# AI Voice Call System with MCP Architecture

This project implements a complete AI voice call system using Model Context Protocol (MCP) architecture. It features real-time speech-to-text (ASR), text-to-speech (TTS), and LLM processing capabilities with support for multiple languages and voice cloning.

## Features

- **Real-time Speech Recognition**: Using OpenAI Whisper for accurate transcription
- **Text-to-Speech**: Multiple TTS engines including XTTS v2 and Kokoro
- **Voice Cloning**: Speaker reference audio for personalized voice generation
- **Multi-language Support**: English, Arabic, and other languages
- **WebSocket Communication**: Real-time bidirectional communication
- **REST API**: Easy integration with web applications

## Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   MCP Client    │    │   MCP Server    │
│   (React)       │◄──►│   (FastAPI)     │◄──►│   (WebSocket)   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                              │                        │
                              │                        ▼
                              │                ┌─────────────────┐
                              │                │   AI Services   │
                              │                │   - Whisper ASR │
                              │                │   - OpenAI LLM  │
                              │                │   - XTTS TTS    │
                              │                │   - Kokoro TTS  │
                              │                └─────────────────┘
```

## Project Structure

```
enhance_two/
├── mcp/
│   ├── mcp_server.py          # Main MCP WebSocket server
│   ├── mcp_client.py          # FastAPI client with REST endpoints
│   ├── TTS_models/
│   │   ├── xtts_v2.py         # XTTS v2 implementation
│   │   └── kokoro_tts.py      # Kokoro TTS implementation
│   ├── Asr_models/
│   │   └── whisper.py         # Whisper ASR implementation
│   └── Results/               # Generated audio files
├── frontend/                  # React frontend
├── supabase/                  # Database schema
└── requirements.txt           # Python dependencies
```

## Prerequisites

- Python 3.10 or higher
- Node.js 16 or higher (for frontend)
- CUDA-compatible GPU (optional, for faster processing)
- OpenAI API key

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd enhance_two
```

### 2. Set up Python Environment

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 3. Environment Configuration

Create a `.env` file in the root directory:

```env
OPENAI_API_KEY=your_openai_api_key_here
MCP_WS_URL=ws://localhost:3000
```

### 4. Set up Frontend (Optional)

```bash
cd frontend
npm install
```

## Usage

### Starting the MCP Server

The MCP server handles all AI processing including ASR, LLM, and TTS:

```bash
python mcp/mcp_server.py
```

The server will start on `ws://localhost:3000` and display:
```
MCP server running on ws://0.0.0.0:3000
```

### Starting the MCP Client (REST API)

The MCP client provides REST endpoints for easy integration:

```bash
python mcp/mcp_client.py
```

The client will start on `http://localhost:8081` and provide the following endpoints:

- `POST /call_pipeline_file` - Complete voice call pipeline

### Starting the Frontend (Optional)

```bash
cd frontend
npm run dev
```

The frontend will be available at `http://localhost:5173`.

## API Usage

### Complete Voice Call Pipeline

Send a POST request to `/call_pipeline_file` with two audio files:

```bash
curl -X POST "http://localhost:8081/call_pipeline_file" \
  -F "asr_audio=@input_voice.wav" \
  -F "speaker_audio=@speaker_reference.wav"
```

**Request Parameters:**
- `asr_audio`: Audio file containing speech to transcribe
- `speaker_audio`: Reference audio file for voice cloning

**Response:**
```json
{
  "type": "response",
  "id": "pipeline-client",
  "status": "ok",
  "payload": {
    "input_transcript": "Hello, how can I help you?",
    "reply_text": "I'd be happy to help you with that!",
    "reply_audio": "base64_encoded_audio_data"
  }
}
```

### Individual Tool Usage

You can also use individual tools via WebSocket:

#### ASR (Speech Recognition)
```json
{
  "type": "request",
  "id": "asr-1",
  "tool": "asr",
  "payload": {
    "audio": "base64_encoded_audio"
  }
}
```

#### TTS (Text-to-Speech)
```json
{
  "type": "request",
  "id": "tts-1",
  "tool": "tts",
  "payload": {
    "text": "Hello, world!",
    "language": "en",
    "speaker": "path/to/speaker.wav"
  }
}
```

#### LLM (Language Model)
```json
{
  "type": "request",
  "id": "llm-1",
  "tool": "llm",
  "payload": {
    "prompt": "What is the weather like today?"
  }
}
```

## TTS Models

### XTTS v2
- **Multilingual support**: English, Arabic, Spanish, French, etc.
- **Voice cloning**: Uses reference audio for personalized voices
- **High quality**: Professional-grade speech synthesis

### Kokoro
- **Lightweight**: 82 million parameters
- **Fast**: Optimized for speed and efficiency
- **Multiple languages**: English, Japanese, Mandarin, Spanish, French, Hindi, Italian, Portuguese

## Supported Languages

- **English** (American & British)
- **Arabic**
- **Spanish**
- **French**
- **Hindi**
- **Italian**
- **Brazilian Portuguese**
- **Japanese**
- **Mandarin Chinese**

## Troubleshooting

### Common Issues

1. **CUDA Out of Memory**
   - Set `gpu=False` in TTS model initialization
   - Reduce batch sizes or use CPU processing

2. **Audio Format Issues**
   - Ensure audio files are in WAV format
   - Check sample rates (16kHz for ASR, 24kHz for TTS)

3. **Model Download Issues**
   - Models are downloaded automatically on first use
   - Ensure stable internet connection
   - Check available disk space

4. **WebSocket Connection Issues**
   - Verify server is running on correct port
   - Check firewall settings
   - Ensure WebSocket URL is correct

### Performance Optimization

- Use GPU acceleration when available
- Pre-load models for faster response times
- Implement audio chunking for long conversations
- Use appropriate audio quality settings

## Development

### Adding New TTS Models

1. Create a new file in `mcp/TTS_models/`
2. Implement the model interface
3. Register the model in `mcp_server.py`
4. Update the tool registry

### Adding New Languages

1. Update language codes in TTS models
2. Add language detection logic
3. Update frontend language selection
4. Test with native speakers

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## Support

For issues and questions:
- Check the troubleshooting section
- Review the API documentation
- Open an issue on GitHub
