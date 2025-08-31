# Task 06 – Deep Fake / AI Street Interview

## Overview
This task asked me to create an AI-generated “deep fake” or “street interview.” The emphasis is on **documenting the workflow and attempts** rather than producing a perfect final product.

## Process & Workflow
1. **Script Creation**  
   - Drafted a short Q&A street interview script focused on AI in student life.  
   - See `script.txt`.  

2. **Prompts & LLM Use**  
   - Used prompts (saved in `prompts.txt`) to refine the script and make it conversational.  
   - Attempted multiple rephrasings to sound natural.  

3. **Text-to-Speech (TTS)**  
   - Tools tried: Play.ht (student version), ElevenLabs (free tier).  
   - Generated separate voices for interviewer and respondent.  
   - Worked well for short clips but limited by credits.  

4. **Lip-Sync / Video Attempts**  
   - Tried D-ID free trial: created a 1-minute clip successfully, but trial restrictions capped usage.  
   - Tested HeyGen: similar trial limit.  
   - Explored Wav2Lip (open-source) on Colab: too GPU-heavy for me to complete.  
   - Fallback: kept audio + script as main deliverable.  

5. **What Worked / What Didn’t**  
   - ✅ Script + TTS audio was successful.  
   - ⚠️ Video attempts limited by free trials.  
   - ⚠️ Open-source option required resources not available on my setup.  

## Reflections
Even without a full polished video, the process taught me how TTS, lip-sync, and media generation tools connect. Documenting successes and failures highlights real constraints when working with free/student tools.  

## Files
- `script.txt` – Interview Q&A script  
- `prompts.txt` – Prompts used  
- `README.md` – Process documentation (this file)

---
To recreate:  
1. Copy script into TTS tool (Play.ht or ElevenLabs).  
2. Generate audio clips.  
3. Try lip-sync with D-ID/HeyGen, or fallback to audio + slides.  
