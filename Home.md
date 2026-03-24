# Sports Commentator from Video

## Abstract
This project presents an automated sports commentary generation system that analyses
sports video footage and produces timestamped, broadcast-style commentary using a two-
stage Large Language Model (LLM) pipeline. The system accepts any sports video as input
and outputs a structured commentary script with per-second timestamps. In Stage 1,
keyframes are extracted from the video at configurable intervals using OpenCV, and each
frame is analysed by Gemini 2.5 Flash (LLM-1), a multimodal vision model, which generates
concise factual scene descriptions. In Stage 2, all scene descriptions are aggregated and
passed to Gemini 2.5 Pro (LLM-2), which synthesises a full, engaging commentary script
mimicking a live sports broadcaster. The system also includes optional text-to-speech
synthesis and an interactive terminal dashboard for ease of use. Two commentary modes are
supported: Live mode for dense real-time coverage and Highlight mode for post-game
summaries. The project demonstrates the effectiveness of chaining multimodal and language
models for automated media content generation.
## 1. Introduction
### Context
Sports broadcasting relies heavily on expert human commentators to describe game events
in real time. With advances in AI, particularly multimodal large language models, it is
now feasible to automate this process. This project explores building an end-to-end
pipeline that takes raw sports video as input and generates professional-grade
commentary text and audio without human intervention.
Motivation
The growing volume of sports content ? including amateur recordings, training sessions,
and international matches ? creates demand for scalable, automated commentary tools.
Existing solutions require expensive proprietary systems. This project demonstrates a
practical, open-API-based alternative using state-of-the-art Gemini models.
## 2. Problem Statement
Sports videos recorded without a commentary track lack the narrative context that makes
them engaging for viewers. Manually adding commentary is time-consuming and requires
domain expertise. The problem is to automatically generate accurate, exciting, and
temporally-aligned commentary from a raw sports video using AI, without any pre-existing
audio or metadata.
## 3. Objectives
? Extract keyframes from sports video at configurable time intervals.
? Identify key game events in each frame using a multimodal vision LLM.
? Generate broadcast-style commentary with timestamps using a language LLM.
? Support both live (dense) and highlight (sparse) commentary modes.
? Provide optional text-to-speech synthesis for audio output.
? Deliver an interactive terminal dashboard for ease of use.
? Accept any sport type and team names as configurable parameters.
## 4. Methodology
### Tools & Technologies
Python 3.9+, OpenCV (cv2) for video processing and frame extraction, Google Gemini API
via google-genai SDK for LLM inference, macOS built-in ’say’ command for TTS, python-
dotenv for API key management, and ANSI escape codes for the terminal dashboard UI.
LLM Justification
LLM-1: Gemini 2.5 Flash ? chosen for its multimodal (vision+text) capability, fast
inference speed, and cost efficiency, making it ideal for processing multiple keyframes
sequentially. LLM-2: Gemini 2.5 Pro ? chosen for superior language generation quality,
larger context window, and ability to synthesise coherent, creative broadcast prose from
structured scene descriptions. Using two distinct model families (Flash for vision
speed, Pro for language quality) provides clear role separation and satisfies the two-
LLM requirement.
Workflow
### Step 1 ? Video Processing: OpenCV loads the video and extracts keyframes at every N
seconds (3s in Live mode, 10s in Highlight mode). Each frame is JPEG-compressed and
Base64-encoded for API transmission. 
### Step 2 ? Visual Analysis (LLM-1): Each keyframe is
sent to Gemini 2.5 Flash with a structured prompt asking for factual scene description
including sport type, key action, and visible game context. 
### Step 3 ? Commentary
Generation (LLM-2): All scene descriptions are assembled into a timeline prompt and sent
to Gemini 2.5 Pro, which generates a full commentary script with [MM:SS] timestamps,
excitement, team references, and a final match summary. 
### Step 4 ? TTS (Optional): The
commentary text is cleaned and spoken aloud using platform-native TTS at 210 wpm to
mimic broadcast energy. 
### Step 5 ? Dashboard: An interactive terminal UI guides
configuration, displays results, and collects user feedback.
Modules
video_processor.py ? frame extraction and Base64 encoding. commentary_generator.py ?
two-LLM pipeline (LLM-1 vision analysis, LLM-2 commentary). tts_engine.py ? cross-
platform speech synthesis. dashboard.py ? interactive terminal dashboard with ANSI
colour UI. main.py ? CLI entry point orchestrating all modules.
## 5. Results and Analysis
### Sample Output
Input: 30-second football goal scene video.
LLM-1 produced accurate frame-by-frame scene descriptions identifying player
positioning, ball movement, and goal celebration.
LLM-2 generated the following commentary (excerpt):
[00:00] The match is underway! Both sides are immediately pressing for possession in
what promises to be a fiercely contested encounter.
[00:10] A swift through-ball splits the defence ? the forward is clean through on goal!
The crowd holds its breath...
[00:20] GOAL! An absolutely stunning finish into the top corner! The stadium erupts as
Team A takes the lead!
SUMMARY: A clinical finish from Team A sealed a well-deserved goal in this exciting
encounter.

## Performance Summary

| Metric                     | Live Mode   | Highlight Mode  |
|--------------------------|------------|-----------------|
| Frame interval           | 3 seconds  | 10 seconds      |
| Max frames               | 60         | 20              |
| Avg. processing time     | ~3–5 min   | ~1–2 min        |
| LLM-1 (per frame)        | ~2–3 sec   | ~2–3 sec        |
| LLM-2 (full script)      | ~5–10 sec  | ~3–5 sec        |
| Commentary accuracy      | High       | Moderate–High   |

## 6. Conclusion
Contributions
This project successfully demonstrates an automated sports commentary pipeline using a
two-LLM architecture. The system can process any sports video and generate engaging,
timestamped commentary without human intervention. The modular design allows easy
extension to different sports, languages, and model providers.
Future Extensions
1. Real-time streaming video support for live broadcasts. 
2. Player and team recognition using object detection models. 
3. Integration with live score APIs for dynamic score injection. 
4. Fine-tuned language models on sport-specific commentary datasets. 
5. Multi-language commentary generation for international audiences. 
6. Web-based dashboard replacing the terminal UI.