# AI Content Creator Pipeline Spec

## Overview
The AI Content Creator System is a modular pipeline designed to produce high-quality, platform-specific content with minimal user input. It leverages specialized prompts and a structured workflow to ensure consistency and conversion.

## Unified Content Workflow
1. **Input**: Core Topic + Target Audience + Key Goal (e.g., "Sell an AI course").
2. **Context Enrichment**: AI fetches trending keywords and related topics.
3. **Drafting**: Segmented generation based on the "Recipes" below.
4. **Refinement**: Self-correction pass (AI reviews its own output for tone/SEO).
5. **Formatting**: Automatic markdown, HTML, or plain text output.

---

## Content Recipes

### 1. Blog Posts / Articles (SEO-Optimized)
- **Goal**: High ranking on Google and reader engagement.
- **Prompt Logic**: 
    - *Role*: Expert Content Marketer.
    - *Structure*: Hooky Title -> Intro with "The Problem" -> Body with H2/H3 headers -> Conclusion with CTA.
    - *Instruction*: "Use transition words, active voice, and incorporate [KEYWORDS] naturally."
- **Workflow**: Outline -> Section-by-section drafting -> SEO Metadata generation.

### 2. Social Media Content (Viral Style)
- **Platforms**: LinkedIn, Twitter (X), Instagram.
- **Prompt Logic**:
    - *Twitter*: Short, punchy, thread-ready. "First tweet must be a scroll-stopping hook."
    - *LinkedIn*: Professional yet personal. "Use whitespace for readability."
    - *Instagram*: Visual descriptions + Caption. "Focus on storytelling and emojis."
- **Workflow**: Generate 5 variations per platform -> Suggest relevant hashtags.

### 3. Email Sequences (The Funnel)
- **Sequence Structure**:
    1. **Welcome**: Introduction + Value delivery.
    2. **Educational**: Solving a specific pain point.
    3. **Soft Sell**: Introducing the product as the solution.
    4. **Hard Sell**: Urgency and "Last Call."
- **Prompt Logic**: "Write subject lines with high open rates (under 50 chars). Focus on benefits, not features."

### 4. YouTube Video Scripts
- **Structure**:
    - **0:00-0:15 (The Hook)**: Visual/Verbal promise.
    - **0:15-1:00 (Intro)**: Context and what they'll learn.
    - **Body**: Three main "Value Bombs."
    - **Outro**: Call to action (Subscribe/Buy).
- **Prompt Logic**: "Write in a conversational, high-energy tone. Include [B-ROLL] suggestions in brackets."

### 5. Product Descriptions
- **Goal**: High conversion on digital product pages.
- **Structure**: 
    - Captivating Headline.
    - The "Transformation" (Before vs. After).
    - Bulleted features with associated *benefits*.
    - Social proof placeholder.
    - Risk-reversal (Guarantee).
- **Prompt Logic**: "Use psychological triggers like scarcity and social proof."

---

## Customization & Tone Control
The system supports "Tone Profiles":
- **Hustler**: High energy, aggressive, results-oriented.
- **Professor**: Educational, calm, data-driven.
- **Friend**: Casual, relatable, empathetic.

## Implementation Guide for Developers
1. **API Selection**: Use `gpt-4o` for high-quality drafting, `gpt-4o-mini` for high-volume social posts.
2. **Storage**: Save generated content in a JSON structure for easy retrieval by the frontend.
3. **Preview**: Render markdown in the dashboard so the user can edit before posting.
