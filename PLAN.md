# PowerPoint Presentation Generator - Implementation Plan

## Overview

Create a CLI script that generates PowerPoint presentations from user-provided text content using an LLM (via OpenRouter API) to structure and enhance the content.

## Features

- Accept user-provided text as input for presentation content
- Optional parameter to specify number of slides
- Model selection from OpenRouter's available models
- Generate a `.pptx` file as output

## Technical Stack

- **Language**: Python 3.10+
- **LLM Provider**: OpenRouter API
- **PowerPoint Generation**: `python-pptx` library
- **CLI Framework**: `argparse` or `click`
- **HTTP Client**: `requests` or `httpx`

## Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   CLI Input     │────▶│   LLM Service   │────▶│  PPTX Generator │
│  (text, model,  │     │  (OpenRouter)   │     │  (python-pptx)  │
│   num_slides)   │     │                 │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

## Implementation Steps

### 1. Project Setup

- [ ] Initialize Python project with `pyproject.toml` or `requirements.txt`
- [ ] Set up virtual environment
- [ ] Install dependencies:
  - `python-pptx`
  - `requests` or `httpx`
  - `click` (optional, for CLI)
  - `python-dotenv` (for environment variables)

### 2. Configuration Module

- [ ] Create config for OpenRouter API base URL
- [ ] Handle API key from environment variable (`OPENROUTER_API_KEY`)
- [ ] Define default model and available model options

### 3. OpenRouter Integration

- [ ] Create OpenRouter client class/module
- [ ] Implement method to list available models (optional enhancement)
- [ ] Implement method to send prompt and receive structured response
- [ ] Design prompt template that instructs LLM to:
  - Parse the input text
  - Structure it into slides with titles and bullet points
  - Return JSON format for easy parsing

### 4. LLM Prompt Design

```
System: You are a presentation designer. Given text content, structure it into
a PowerPoint presentation. Return a JSON object with the following structure:
{
  "title": "Presentation Title",
  "slides": [
    {
      "title": "Slide Title",
      "content": ["Bullet point 1", "Bullet point 2", ...]
    }
  ]
}

User: Create a presentation with {num_slides} slides from the following content:
{user_text}
```

### 5. PowerPoint Generator Module

- [ ] Create function to generate PPTX from structured data
- [ ] Implement title slide creation
- [ ] Implement content slide creation with bullet points
- [ ] Add basic styling/formatting options
- [ ] Handle output file naming and path

### 6. CLI Interface

- [ ] Implement main CLI entry point
- [ ] Required argument: `--text` or positional argument for content
- [ ] Optional argument: `--slides` or `-n` for number of slides
- [ ] Required argument: `--model` or `-m` for model selection
- [ ] Optional argument: `--output` or `-o` for output filename
- [ ] Add `--list-models` flag to show available models

### 7. Error Handling

- [ ] Handle missing API key
- [ ] Handle API request failures
- [ ] Handle invalid model selection
- [ ] Handle malformed LLM responses
- [ ] Provide helpful error messages

### 8. Testing

- [ ] Unit tests for LLM response parsing
- [ ] Unit tests for PPTX generation
- [ ] Integration tests for full workflow
- [ ] Test with various input lengths and slide counts

## File Structure

```
powerpoint-maker/
├── pyproject.toml
├── README.md
├── .env.example
├── src/
│   └── powerpoint_maker/
│       ├── __init__.py
│       ├── __main__.py
│       ├── cli.py
│       ├── config.py
│       ├── openrouter.py
│       ├── pptx_generator.py
│       └── prompts.py
└── tests/
    ├── __init__.py
    ├── test_openrouter.py
    └── test_pptx_generator.py
```

## Usage Examples

```bash
# Basic usage
python -m powerpoint_maker "Your presentation content here..." --model openai/gpt-4

# With slide count
python -m powerpoint_maker "Content..." --model anthropic/claude-3-opus -n 5

# With custom output file
python -m powerpoint_maker "Content..." --model openai/gpt-4 -o my_presentation.pptx

# List available models
python -m powerpoint_maker --list-models

# Read content from file
python -m powerpoint_maker --file input.txt --model openai/gpt-4
```

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `OPENROUTER_API_KEY` | API key for OpenRouter | Yes |

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| python-pptx | ^0.6.21 | PowerPoint file generation |
| requests | ^2.31.0 | HTTP client for API calls |
| click | ^8.1.0 | CLI framework |
| python-dotenv | ^1.0.0 | Environment variable loading |

## Future Enhancements

- Support for reading content from files (txt, md, docx)
- Custom slide templates/themes
- Image generation for slides
- Speaker notes generation
- Export to PDF option
- Interactive mode for slide-by-slide refinement
- Support for multiple LLM providers beyond OpenRouter
