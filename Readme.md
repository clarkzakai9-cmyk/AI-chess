# 🤖 AI Game Battle Arena - Live Commentary Edition

An autonomous AI gaming system where AI models play Chess, Ultimate Tic-Tac-Toe, and Othello while providing live commentary with text-to-speech!

![Version](https://img.shields.io/badge/version-2.0-blue)
![Python](https://img.shields.io/badge/python-3.7+-green)
![License](https://img.shields.io/badge/license-MIT-brightgreen)

## ✨ Features

- **Three Classic Games**: Chess, Ultimate Tic-Tac-Toe, and Othello
- **AI vs AI Battles**: Watch different AI models compete
- **Live Commentary**: AI-generated play-by-play with text-to-speech
- **Auto-Setup**: Automatically downloads required models on first run
- **Sound Effects**: Procedural audio generation for moves and events
- **Visual Effects**: Particle systems and smooth animations

## 📋 Requirements

### 1. Ollama (Required)

Ollama is an AI runtime that runs the language models. You must install it first:

- **Website**: https://ollama.ai
- **macOS**: `brew install ollama`
- **Linux**: `curl -fsSL https://ollama.ai/install.sh | sh`
- **Windows**: Download installer from https://ollama.ai

After installation, make sure Ollama is running in the background.

### 2. Python Dependencies

```bash
pip install pygame chess pyttsx3 ollama
```

## 🚀 Quick Start

1. **Install Ollama** (see above)
2. **Install Python packages**:
   ```bash
   pip install pygame chess pyttsx3 ollama
   ```
3. **Run the game**:
   ```bash
   python game.py
   ```

That's it! The game will automatically download the required AI models (~3GB total) on first run.

## 📦 First Run

On first launch, the game will:

1. ✅ Check if Ollama is installed and running
2. 📥 Download required models (gemma2:2b ~1.6GB, llama3.2:1b ~1.3GB)
3. 🎮 Start the game once setup is complete

**Note**: The initial download may take 5-10 minutes depending on your internet speed.

## 🎮 How to Play

The game is fully autonomous - just watch the AIs battle!

### Controls

- **ESC**: Quit the game
- **SPACE**: Switch to next game (when current game ends)

### Game Rotation

1. **Chess** - Classic 8x8 chess with full rules
2. **Ultimate Tic-Tac-Toe** - Meta-game strategy
3. **Othello** - Disk-flipping board control

## 🔧 Configuration

You can customize the AI models in the code:

```python
class Config:
    WHITE_MODEL = "gemma2:2b"       # Player 1 model
    BLACK_MODEL = "llama3.2:1b"     # Player 2 model
    COMMENTATOR_MODEL = "gemma2:2b" # Commentary model
```

Available models: https://ollama.ai/library

## 🐛 Troubleshooting

### "Ollama Not Found" Error

Make sure Ollama is installed and running:
```bash
# Test if Ollama is working
ollama list
```

If this command fails, reinstall Ollama from https://ollama.ai

### Text-to-Speech Not Working

TTS requires system support:
- **macOS/Linux**: Should work out of the box
- **Windows**: May need additional setup for pyttsx3

The game will continue to work without TTS, showing text commentary only.

### Model Download Failed

If automatic download fails, manually pull the models:
```bash
ollama pull gemma2:2b
ollama pull llama3.2:1b
```

### Performance Issues

- Close other applications
- Reduce model size (try smaller models like `tinyllama`)
- Make sure you have at least 8GB RAM

## 🎨 Customization

### Change Games

Edit the `Director.__init__` method to add or remove games:

```python
self.games = ["CHESS", "ULTIMATE TTT", "OTHELLO"]
```

### Adjust Commentary Frequency

Modify the `comment_on_move` calls in `Director.update()` to control when commentary is generated.

### Custom Sound Effects

Edit the `SoundManager._generate_sounds()` method to create your own procedural sounds.

## 📝 System Requirements

- **RAM**: 8GB minimum (for running AI models)
- **Storage**: 5GB free space (for models and assets)
- **OS**: Windows 10+, macOS 10.15+, or Linux
- **Internet**: Required for initial model download

## 🙏 Credits

- **Ollama**: AI runtime by Ollama team
- **Python-Chess**: Chess logic library
- **Pygame**: Graphics and game loop
- **pyttsx3**: Text-to-speech engine

## 📄 License

MIT License - Feel free to modify and share!

## 🤝 Contributing

Found a bug or want to add features? Feel free to:
1. Fork the repository
2. Make your changes
3. Share your improvements!

---

**Enjoy watching the AI battles! 🎮🤖**
