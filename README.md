# Promptasynth-engine-
Core AI prompt engine that generates optimized product listings and marketing content for multiple platforms.
promptasynth-engine/
├─ README.md
├─ LICENSE           # Apache 2.0
├─ src/
│   └─ engine.py      # Core prompt engine code
├─ examples/
│   ├─ sample_input_output.json
│   ├─ amazon_blanket_prompt.json
│   ├─ jumia_blanket_prompt.json
│   └─ ebay_blanket_prompt.json
├─ tests/
│   └─ test_engine.py
└─ CONTRIBUTING.md
# PromptaSynth Engine

## Overview
Core AI engine that generates optimized listings, marketing content, and social media posts for multiple e-commerce platforms.

## Features
- Platform-specific prompts: Amazon, Jumia, eBay
- Social media content generation
- Customizable output formats
- Example workflow: Input product details → Output platform-optimized content

## Installation
1. Clone repo: `git clone https://github.com/yourusername/promptasynth-engine.git`
2. Install dependencies: `pip install -r requirements.txt`
3. Run engine: `python src/engine.py`

## Usage Example
See `examples/sample_input_output.json` and platform-specific prompts for Amazon, Jumia, and eBay.

## Contributing
Fork, branch, submit PRs.

##amazon_blanket_prompt.json

{
  "input": {
    "platform": "Amazon",
    "product_name": "20lb breathable weighted blanket",
    "business_name": "CozyBlankets",
    "product_features": ["breathable", "soft", "durable"]
  },
  "output": {
    "title": "CozyBlankets 20lb Breathable Weighted Blanket – Soft & Durable Comfort",
    "description": "Experience the ultimate comfort with CozyBlankets’ 20lb breathable weighted blanket. Designed to enhance relaxation and improve sleep quality, perfect for every season.",
    "bullet_points": [
      "Breathable and soft material",
      "Durable stitching and long-lasting comfort",
      "Promotes relaxation and stress relief"
    ]
  }
}

##jumia_blanket_prompt.json

{
  "input": {
    "platform": "Jumia",
    "product_name": "20lb breathable weighted blanket",
    "business_name": "CozyBlankets",
    "product_features": ["breathable", "soft", "durable"]
  },
  "output": {
    "title": "CozyBlankets 20lb Breathable Weighted Blanket – Comfort & Durability",
    "description": "Enjoy the luxury of CozyBlankets’ 20lb breathable weighted blanket, crafted for comfort and long-lasting use. Perfect for relaxation, sleep improvement, and everyday comfort.",
    "features": [
      "Soft breathable fabric",
      "Durable & high-quality stitching",
      "Ideal for relaxation and stress relief"
    ]
  }
}

##ebay_blanket_prompt.json

{
  "input": {
    "platform": "eBay",
    "product_name": "20lb breathable weighted blanket",
    "business_name": "CozyBlankets",
    "product_features": ["breathable", "soft", "durable"]
  },
  "output": {
    "title": "CozyBlankets 20lb Breathable Weighted Blanket – Soft & Durable",
    "description": "CozyBlankets’ 20lb breathable weighted blanket is your perfect companion for comfort and relaxation. Designed for quality and style, suitable for any season.",
    "highlights": [
      "Soft, breathable material",
      "Durable & long-lasting",
      "Supports relaxation and better sleep"
    ]
  }
}
