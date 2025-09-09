# 🏡 Virtual Staging AI — n8n Workflow

This n8n workflow automates the process of transforming empty room photos into professionally staged interiors using AI-powered image generation. It collects user inputs via a form, generates a photorealistic staging prompt, processes the image with OpenAI's image model, and delivers the final result via email.

---

## 🚀 Features

- 📥 Form-based image submission
- 🧠 AI-generated staging prompts tailored to room type and style
- 🎨 Image enhancement using OpenAI's `gpt-image-1` model
- ☁️ Google Drive integration for file upload and sharing
- 📧 Automated email delivery of staged image

---

## 🧩 Workflow Overview

### 1. **Form Submission**
- Triggered via `formTrigger` node titled **Virtual Staging AI**
- Collects:
  - Name
  - Image File (single)
  - Room Type (e.g., Bedroom, Kitchen)
  - Interior Style (e.g., Modern, Japandi)
  - Email
  - Special Notes (optional)

### 2. **Image Upload**
- Original image is uploaded to Google Drive
- Shared publicly with view-only permissions

### 3. **Prompt Generation**
- Uses LangChain agent node to generate a precise staging prompt
- Prompt includes room type, style, and user notes
- System message ensures architectural integrity and realism

### 4. **Image Generation**
- Sends image and prompt to OpenAI's image edit endpoint
- Returns a photorealistic staged version of the original image

### 5. **File Conversion & Upload**
- Converts AI output to binary
- Uploads final image to Google Drive
- Shares staged image publicly

### 6. **Email Notification**
- Sends email to user with:
  - Link to original image
  - Link to staged image
  - Summary of selected options and notes

---

## 🛠️ Technologies Used

| Tool            | Purpose                                  |
|-----------------|------------------------------------------|
| n8n             | Workflow orchestration                   |
| OpenAI API      | Image generation via `gpt-image-1`       |
| LangChain Agent | Prompt engineering for staging requests  |
| Google Drive    | File storage and sharing                 |
| Gmail API       | Automated email delivery                 |

---

## 📸 Example Use Case

A user uploads an empty photo of a living room, selects “Japandi” style, and adds a note like “Include soft lighting and a reading nook.” The workflow:
1. Generates a prompt like:  
   _“Stage a Japandi-style living room with soft lighting, neutral tones, and a cozy reading nook. Preserve architectural elements.”_
2. Sends it to OpenAI
3. Returns a high-resolution image with realistic furniture and decor
4. Emails the result to the user

---

## 📬 Output Email Sample
Subject: Virtual Staging AI: John Doe

Hi there!

Thank you for using Virtual Staging AI.

Here is your new image for "John Doe": [Staged Image Link] Original Image: [Original Image Link] Type: Living Room Style: Japandi Special Notes: Include soft lighting and a reading nook

Best regards, Virtual Staging AI

---

## 🧠 Prompt Engineering Notes

The system message ensures:
- No alteration of architectural features
- Realistic lighting and shadows
- Proper furniture scale and placement
- Clean, direct, and visually rich prompt language

---

## 📎 Setup Instructions

1. Clone this repo
2. Import the workflow JSON into n8n
3. Configure credentials:
   - OpenAI API Key
   - Google Drive OAuth
   - Gmail OAuth
4. Deploy the webhook endpoint
5. Share the form link with users

---

## 📄 License

MIT License — feel free to adapt and improve!

---

## 🙌 Credits

Created by [Eric Flores](https://github.com/eric-arctix)  
Inspired by the power of AI + automation to elevate real estate visuals.

