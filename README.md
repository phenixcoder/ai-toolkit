# ai-toolkit

A collection of standalone scripts (shell, Node.js, etc.) designed to be added to your `$PATH` for quick command-line access. Includes tools for AI-powered image and video generation.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/phenixcoder/ai-toolkit.git
cd ai-toolkit
```

### 2. Run the Setup Script

```bash
./bin/setup
```

This will:
- Detect your shell (Bash, Zsh, Fish, etc.)
- Add `ai-toolkit/bin` to your `$PATH`
- Create `~/.config/ai-toolkit/config.env` for storing API keys
- Make all scripts executable

### 3. Reload Your Shell

Apply the changes by reloading your shell configuration:

```bash
source ~/.bashrc  # For Bash
# OR
source ~/.zshrc   # For Zsh
```

### 4. Add Your API Keys

Edit the configuration file to add your API keys:

```bash
nano ~/.config/ai-toolkit/config.env
```

Add the following API keys:
- **Google Gemini API Key**: Get from https://aistudio.google.com/app/apikey
- **Veo 3.1 API Key**: Get from your Veo 3.1 provider

```bash
GOOGLE_API_KEY=your_google_api_key_here
VEO3_API_KEY=your_veo3_api_key_here
```

### 5. Verify Installation

Test that everything is working:

```bash
# Check if tools are accessible
genimage --help
genvideo --help
```

### 6. Start Creating!

Now you're ready to use the tools:

```bash
# Generate an image
genimage "A beautiful sunset over the ocean"

# Generate a video
genvideo "A drone flying through a forest"
```

## Quick Setup (Alternative)

If you prefer manual setup, run:

```bash
cd ai-toolkit
export PATH="$PATH:$(pwd)/bin"
```

Then create the config file manually:

```bash
mkdir -p ~/.config/ai-toolkit
cp config.env.example ~/.config/ai-toolkit/config.env  # If available
```

## Installation (Manual)

Clone this repository and add it to your `$PATH`:

```bash
git clone https://github.com/phenixcoder/ai-toolkit.git
export PATH="$PATH:$(cd ai-toolkit && pwd)/bin"
```

Or add to your shell profile (~/.bashrc, ~/.zshrc, etc.):

```bash
export PATH="$PATH:/path/to/ai-toolkit/bin"
```

## Available Tools

### 1. **setup** - Configuration Tool

Initializes the toolkit and sets up your environment.

```bash
setup
```

Features:
- Automatically detects your shell (Bash, Zsh, etc.)
- Adds toolkit to `$PATH`
- Creates configuration directory
- Makes all scripts executable

### 2. **genimage** - Image Generation

Generate images from text prompts using Google Gemini.

```bash
genimage [options] <prompt>
```

**Options:**
- `-h, --help` - Show help message
- `-o, --output FILE` - Output file path (default: `image_<timestamp>.png`)
- `-m, --model MODEL` - Model to use (default: `gemini-2.0-flash`)
- `-s, --size SIZE` - Image size: `small` (512x512), `medium` (768x768), `large` (1024x1024)
- `--width WIDTH` - Custom width (requires `--height`)
- `--height HEIGHT` - Custom height (requires `--width`)

**Examples:**
```bash
# Basic usage
genimage "A sunset over mountains"

# With custom output and size
genimage -o my_image.png -s large "A futuristic city skyline"

# Custom dimensions
genimage --width 1920 --height 1080 "A cat wearing sunglasses"
```

**Requirements:**
- Google Gemini API key (get from: https://aistudio.google.com/app/apikey)
- Add `GOOGLE_API_KEY` to `~/.config/ai-toolkit/config.env`

### 3. **genvideo** - Video Generation

Generate videos from text prompts using Veo 3.1.

```bash
genvideo [options] <prompt>
```

**Options:**
- `-h, --help` - Show help message
- `-o, --output FILE` - Output file path (default: `video_<timestamp>.mp4`)
- `-d, --duration SECS` - Video duration in seconds (default: 10, max: 60)
- `-f, --fps FPS` - Frames per second (default: 24)
- `-q, --quality QUALITY` - Quality level: `low`, `medium`, `high` (default: high)
- `--aspect RATIO` - Aspect ratio: `16:9`, `9:16`, `1:1` (default: 16:9)

**Examples:**
```bash
# Basic usage
genvideo "A drone flying over a city"

# With custom duration and quality
genvideo -o my_video.mp4 -d 15 -q high "A sunset timelapse"

# Portrait mode
genvideo --aspect 9:16 "A cat running through a field"
```

**Requirements:**
- Veo 3.1 API key
- Add `VEO3_API_KEY` to `~/.config/ai-toolkit/config.env`
- Note: Video generation is computationally intensive and may take several minutes

## Configuration

Edit `~/.config/ai-toolkit/config.env` to add your API keys:

```bash
# Google Gemini API Key (for image generation)
# Get it from: https://aistudio.google.com/app/apikey
GOOGLE_API_KEY=your_key_here

# Veo3.1 API Key (for video generation)
VEO3_API_KEY=your_key_here
```

## Directory Structure

```
ai-toolkit/
├── bin/
│   ├── setup          # Setup script (adds toolkit to $PATH)
│   ├── genimage       # Image generation script
│   └── genvideo       # Video generation script
├── node-scripts/
│   ├── genimage-helper.js   # Backend for image generation
│   └── genvideo-helper.js   # Backend for video generation
└── README.md
```

## Development

To add new scripts:
1. Create your script in `bin/` (for shell) or `node-scripts/` (for Node.js)
2. Make it executable: `chmod +x script-name`
3. Add shebang at the top (`#!/bin/bash` or `#!/usr/bin/env node`)
4. Test locally
5. Update this README
6. Commit and push

## Requirements

- Bash or Zsh shell
- Node.js (for helper scripts)
- API keys for the services (Google Gemini, Veo 3.1)

## License

MIT
