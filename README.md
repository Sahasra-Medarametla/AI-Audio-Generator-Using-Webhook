**AI Podcast Generator using n8n & Murf.ai & Webhook**
**Introduction**

This project builds an AI Podcast Generator using n8n.
The system automatically creates a podcast script and audio from a topic provided by the user.

The workflow is triggered using a Webhook, making it possible to connect with web applications or APIs.

**How It Works**

The workflow follows this process:

-Send Topic using Webhook

-Generate Podcast Script using AI

-Convert Script to Voice

-Return Podcast Audio Link

**Tools Used**

n8n – Workflow automation platform

Google Gemini AI – Generates podcast scripts

Murf.ai – Converts text into natural voice audio

Webhook Node – Receives user request

Respond to Webhook Node – Sends response back to user

**Workflow Steps**

1. Webhook Trigger

The workflow starts when a request is sent to the Webhook URL with a podcast topic.

Example request:

Topic: The history of artificial intelligence

The Webhook receives the topic and passes it to the next step.

2. Generate Podcast Script

The Basic LLM Chain node uses the Google Gemini model to generate a conversational podcast script.

The script:

Is around 2 minutes long

Uses a friendly and engaging tone

Is generated as plain text

3. Convert Script to Audio

The generated script is sent to Murf.ai API using an HTTP Request node.

Murf.ai converts the script into natural-sounding speech.

Example voice:

en-US-natalie (American female voice)

4. Download Podcast Audio

Another HTTP Request node downloads the generated audio file (MP3) from Murf.ai.

5. Respond to Webhook

The Respond to Webhook node sends the final result back to the user.

The response may include:

-Podcast script

-Audio file link

-Downloadable MP3 file

**Workflow Architecture**

Webhook

↓

Generate Script (Gemini AI)

↓

Convert Text to Speech (Murf.ai)

↓

Download Audio File

↓

Respond to Webhook

**Output**

The system returns:

-AI-generated podcast script

-Podcast audio file (MP3)

**Benefits**

-Can be connected to web apps or APIs

-Fully automated podcast generation

-Converts text into natural voice audio

-Only requires a topic as input

**Future Improvements**

-Support multiple podcast voices

-Add longer podcast episodes

-Integrate with podcast publishing platforms

-Add background music
