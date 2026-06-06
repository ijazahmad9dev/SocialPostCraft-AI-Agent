# SocialPostCraft AI Agent

A professional multi-agent social media content generator that drafts LinkedIn, Facebook, and X (Twitter) posts and saves them as Gmail drafts. Built with LangGraph, Gemini, Gradio, and the Gmail API.

## Overview

SocialPostCraft AI Agent uses an AI-driven workflow to:
  1. Generate engaging social media content from a user-provided topic.
  2. Evaluate the generated content and improve it until quality criteria are met.
  3. Create platform-specific posts for LinkedIn, Facebook, and X (Twitter).
  4. Save the final result as a Gmail draft for review or scheduling.
  5. Provide a clean Gradio UI for easy interaction.

## Agents
  1. Generator: Creates content from the topic.
  2. Evaluator: Reviews the content and loops back for improvement if needed.
  3. Post Generator: Produces structured posts for each social platform.
  4. Gmail Agent: Saves the final post draft to Gmail.

## Project Structure
```bash
project/
│
├── agent.py         # Core workflow logic and Gmail draft integration
├── main.py          # Gradio UI frontend and user interaction
├── assets/          # UI assets and screenshots
├── credentials.json # Gmail OAuth credentials template
├── token.pkl        # Gmail OAuth token (generated after authorization)
├── requirements.txt # Dependency list
└── README.md        # Project documentation
```

## Installation

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/social-pulse-ai.git
cd social-media-posts-generator
```

### 2. Create and activate a virtual environment
```bash
python -m venv .venv
source .venv/bin/activate  # Linux / macOS
.venv\Scripts\activate    # Windows
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Gmail credentials
- Download your Gmail OAuth credentials and save them as `credentials.json` in the project root.
- Run the app once to initialize the OAuth flow and generate `token.pkl`.

### 5. Run the app
```bash
python main.py
```

## Usage
- Enter a topic in the UI.
- Click **Generate Posts** to create LinkedIn, Facebook, and X (Twitter) content.
- Click **Save to Gmail Draft** to save the generated posts as a Gmail draft.

