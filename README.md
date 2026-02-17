# WanderVision-Generative-AI-Travel-Planner
WanderVision is an AI-powered travel itinerary generator that creates personalized travel visuals using Gemini and Stable Diffusion. It transforms customer data into detailed prompts to generate tailored, high-quality images that reflect destinations, preferences and planned activities.
# Overview

This project is designed to build an AI-powered Travel Itinerary Generator that creates personalized travel visuals based on customer preferences, destinations, activities, and demographics. The system combines Large Language Models with diffusion models to transform structured travel data into high-quality, customized images.

The entire workflow involves preparing structured customer data, generating context-aware prompts using an LLM, and producing personalized visuals using Stable Diffusion. The solution is designed for travel agencies, hospitality platforms, and marketing teams seeking scalable personalization.

# Generative AI Architecture

The platform integrates:

Gemini for prompt generation

Stable Diffusion (v1.5 / XL) for image generation

InstructPix2Pix for image refinement

Customer data is processed into structured prompts that capture travel mood, lighting, season, and activities. These prompts are passed to the diffusion model to generate personalized visuals.

# Data Preparation

Before generating images, structured travel data must be created. This includes:

Customer demographics

Destination details

Travel type (romantic, adventure, family, luxury)

Activities and preferences

Seasonal context

A Python script formats this data into prompt-ready inputs.

# Prompt Engineering

The LLM converts structured JSON data into detailed visual prompts.

Example use cases:

Generate cinematic prompts for romantic travel

Add lighting, camera lens, and mood descriptions

Include landmark-specific visual elements

File for Prompt Generation:
prompt_generator.py

# Image Generation

Once prompts are generated, Stable Diffusion creates high-resolution travel visuals.

File to Run Image Generation:
generate_images.py

Key configurable parameters:

Guidance scale

Inference steps

Negative prompts for quality control

# Image Customization

InstructPix2Pix allows users to refine images after generation.

Examples:

Change season from summer to winter

Adjust lighting to sunset

Modify artistic style

File for Image Editing:
edit_images.py

Project Structure
TravelAI/
├─ app.py
├─ data_preparation.py
├─ prompt_generator.py
├─ generate_images.py
├─ edit_images.py
├─ models/
├─ outputs/
├─ requirements.txt
├─ templates/
│   └─ index.html
└─ readme.md

# Prerequisites

Python 3.10

GPU-enabled environment (recommended)

Required Libraries: Install via
pip install -r requirements.txt

 # Setup Instructions

Create and activate a virtual environment

Install required dependencies

Configure API keys for Gemini

Run app.py to launch the application

# Execution Flow

Input customer travel details

Generate structured prompts using Gemini

Create personalized images using Stable Diffusion

Refine visuals using InstructPix2Pix

Display or download final outputs

# Use Case Impact

Automates personalized travel marketing

Reduces dependency on stock photography

Enables scalable content creation

Enhances customer engagement through AI-driven visuals

File for Data Processing:
data_preparation.py
