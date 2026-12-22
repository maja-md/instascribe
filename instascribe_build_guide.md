# Single-Purpose Transcription Tool — AI Build Guide
Use this reusable prompt blueprint to build a fast, privacy-first browser transcription app modeled after InstaScribe.

## 1. Tool Brief (Fill This In First)
- Tool Name: [e.g., InstaScribe]
- One-Line Promise: [e.g., Upload a video or audio clip, get the spoken words transcribed in seconds.]
- Target Audience: [e.g., Marketers, content creators, researchers, and writers]
- Maximum File Size: [e.g., 20 MB]
- Supported File Types: [e.g., mp4, mov, webm, mp3, wav, m4a, ogg, aac]
- Visual Aesthetic: [e.g., Minimal single-card interface, clean typography, clear drag-and-drop upload zone]

## 2. Core Layout & UI States
- Header: Display the tool name and one-line promise clearly at the top.
- Upload Zone: A prominent drag-and-drop and file-picker box showing accepted formats and the 20 MB limit upfront.
- Processing State: Show a clear loading indicator while the file is being transcribed.
- Error State: Display friendly, specific messages if a file is empty, over the size limit, or an unsupported format before sending anything.
- Result View: Render the finished transcript in a clean, readable box with one-click Copy Text and Download .txt buttons, plus a Start Over option.

## 3. Functional Rules & Privacy Logic
- Client-Side Validation: Check file size and file extension immediately in the browser so invalid files never waste processing time.
- Audio Extraction: Automatically handle both audio files and video containers by extracting or reading the audio track for speech-to-text.
- Zero Retention: Do not require user accounts, logins, or database storage—keep the transcript strictly in temporary browser state so refreshing clears everything.

## 4. Instructions for the AI Builder
1. Read the Tool Brief above and outline the single-page user flow and error states before generating code.
2. Keep the interface focused on one core task with zero navigation clutter.
3. Ensure the upload box, transcript viewer, and copy/download buttons work smoothly on both desktop and mobile screens.
