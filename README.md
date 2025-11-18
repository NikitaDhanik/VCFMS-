# VCFMS-
VCFMS is an advanced voice-enabled desktop application that allows users to manage files and folders using natural spoken commands. Built with Python, Tkinter, Speech-to-Text (STT), BERT NLP, and RapidFuzz entity matching, the system transforms traditional manual file exploration into a fluid, conversational, and fully hands-free experience.
✨ Key Features

🎤 Voice-Controlled File Operations

Perform actions such as:
	•	Open files and folders
	•	Copy, move, paste
	•	Rename
	•	Delete (with confirmation)
	•	Create new files/folders
	•	Search for items using voice

🧠 BERT-based NLP Intent Engine
	•	Understands English + Hinglish
	•	Extracts user intent from natural speech
	•	Handles informal commands like:
“isko delete karo”, “name change music”, “folder open”

🔍 Fuzzy Entity Recognition
	•	Identifies the closest matching file/folder
	•	Works even with partial filenames or mispronunciation
	•	Example: Saying “open organ” → finds organ, organ.pdf, etc.

🖥️ Interactive Tkinter GUI
	•	Dynamic file explorer with Treeview
	•	Search bar with live filtering
	•	Path navigation
	•	Real-time display of recognized speech

🔊 macOS-safe TTS Feedback
	•	Uses native say command for stable speech output
	•	Confirms user actions like
“Folder opened”, “File deleted”, “Item renamed successfully”

⚙️ Multithreaded, Non-Blocking Architecture
	•	Continuous listening mode
	•	Smooth GUI performance
	•	Background STT + NLP processing
