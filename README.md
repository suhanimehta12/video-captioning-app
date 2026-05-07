🎬 AI Video Caption Generator

A simple AI-powered tool that understands videos and generates natural language captions for them. Upload a video, and the system extracts key frames, analyzes them using a vision transformer model, and returns a meaningful description of what’s happening.

LIVE DEMONSTRATION LINKS:
FRONTEND : "https://glistening-bavarois-f92dd1.netlify.app/",
BACKEND : "https://video-captioning-app-pgo9.onrender.com"

🚀 What it does
Upload short video files (.mp4, .avi)
Extracts key frames automatically using OpenCV
Generates captions using the BLIP vision-language model
Returns a confidence score for the prediction
Shows processing time for each video
Lightweight frontend built with Vanilla JS + Tailwind
FastAPI backend handling model inference
🧠 Tech Stack
Part	Tech Used
Backend	Python, FastAPI, Uvicorn
AI Model	BLIP (Hugging Face Transformers)
Computer Vision	OpenCV, Pillow
ML / Math	PyTorch, NumPy
Frontend	HTML, JavaScript, Tailwind CSS
📁 Project Structure
video-caption-app/
│
├── backend/
│   ├── main.py        # API endpoints
│   ├── model.py       # BLIP model loading + inference
│   ├── utils.py       # frame extraction logic
│   └── requirements.txt
│
├── frontend/
│   └── index.html     # simple UI for uploading videos
│
└── README.md
▶️ How to run it locally
Backend
cd backend
pip install -r requirements.txt
uvicorn main:app --reload

Once it runs, backend will be available at:

http://localhost:8000
Test API manually
curl -X POST http://localhost:8000/generate-caption \
  -F "file=@sample.mp4"
Frontend

Just open the file:

frontend/index.html

Make sure the API URL inside it points to:

http://localhost:8000/generate-caption
☁️ Deployment
Backend (Render)
Push backend/ to GitHub
Create new Web Service on Render
Use:
Build Command: pip install -r requirements.txt
Start Command: uvicorn main:app --host 0.0.0.0 --port $PORT
Frontend (Netlify)

Then:

Drag & drop frontend/ into Netlify

⚠️ Notes
First run may take time because BLIP model downloads (~1GB)
Works best with short videos (5–20 seconds)
Make sure video has clear frames for better captions
💡 Where this can be used
Auto video description generation
Content tagging for media libraries
Accessibility tools (video understanding for visually impaired users)
Social media content analysis
AI-based video search systems
📄 License

MIT — feel free to use and modify.
