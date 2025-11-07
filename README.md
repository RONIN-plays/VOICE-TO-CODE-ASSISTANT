🎙️ Voice-to-Code Assistant
An AI-based project that converts spoken language into executable programming code.
📖 Overview

The Voice-to-Code Assistant is an AI-powered tool designed to transform voice commands into syntactically correct programming code.
By integrating speech recognition and natural language code generation, it simplifies coding for beginners, enhances productivity, and promotes accessibility for users with limited typing ability.

This project combines OpenAI Whisper (for speech-to-text conversion) and CodeGen (for natural-language-to-code generation), creating an intelligent assistant capable of understanding spoken instructions and generating real-time code outputs.

🧠 Core Features

🎤 Voice Input: Capture user commands through microphone or audio file.

🗣️ Speech Recognition: Convert spoken language into text using Whisper.

💻 Code Generation: Use Hugging Face CodeGen model to generate valid code.

⚙️ Multi-language Support: Extendable to Python, C, or Java-based syntax.

💾 Output Options: Display or save the generated code for further use.

🏗️ System Architecture
+-------------------------+
|   User Voice Input      |
+-----------+-------------+
            |
            v
+-------------------------+
|  Speech-to-Text Model   |
|      (Whisper)          |
+-----------+-------------+
            |
            v
+-------------------------+
|   Text-to-Code Model    |
|       (CodeGen)         |
+-----------+-------------+
            |
            v
+-------------------------+
|   Display / Save Output |
+-------------------------+

🔧 Technologies Used

Programming Language: Python

Speech Recognition: Whisper / OpenAI API

Code Generation: Hugging Face CodeGen (Salesforce/codegen-350M-mono)

Libraries:

transformers

torch

sounddevice

scipy

speechrecognition
