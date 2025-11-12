# 🧠 AI Medical Image Analyzer

**An intelligent medical imaging analysis web app powered by Groq's LLaMA model.**

This Flask-based application allows users to upload medical images (X-rays, MRIs, CT scans, etc.) and receive a **detailed AI-generated diagnostic report**.  
The app provides structured medical insights, simplified patient explanations, and references to medical literature — all neatly formatted in Markdown.

---

## 🚀 Features

- 🩻 **AI-Powered Medical Image Analysis** using Groq’s LLaMA model  
- 📋 **Detailed diagnostic reports** (Findings, Diagnoses, Explanations)  
- 💬 **Simplified patient-friendly summaries**  
- 🔍 **Research-based insights** (simulated via AI prompt)  
- 🖼️ Supports image formats: `png`, `jpg`, `jpeg`, `dicom`  
- 🌐 Built with **Flask**, **Groq API**, and **Markdown Rendering**

---

## 🧩 Tech Stack

| Component | Technology |
|------------|-------------|
| **Backend** | Flask (Python) |
| **AI Model** | Groq API (`meta-llama/llama-4-scout-17b-16e-instruct`) |
| **Frontend** | HTML (Flask Templates) + Markdown |
| **Libraries** | werkzeug, markdown, markupsafe, base64 |

---

## 📁 Project Structure

AI-Medical-Image-Analyzer/
│
├── app.py # Main Flask app
├── templates/
│ └── index.html # HTML file for upload and result display
├── uploads/ # Folder for uploaded images
├── requirements.txt # Project dependencies
└── README.md # Documentation

yaml
Copy code

---

## ⚙️ Installation Steps

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/your-username/AI-Medical-Image-Analyzer.git
cd AI-Medical-Image-Analyzer
2️⃣ Create and Activate Virtual Environment
bash
Copy code
python -m venv venv
source venv/bin/activate     # macOS/Linux
venv\Scripts\activate        # Windows
3️⃣ Install Dependencies
bash
Copy code
pip install -r requirements.txt
4️⃣ Create Uploads Folder
bash
Copy code
mkdir uploads
🔑 Groq API Setup
Go to https://console.groq.com

Log in and create an API key.

Enter this API key in the web form during analysis.

▶️ Run the App
bash
Copy code
python app.py
Then open your browser and go to:
👉 http://127.0.0.1:5000

🩺 Usage Guide
Enter your Groq API Key.

Upload a medical image (.png, .jpg, .jpeg, or .dicom).

Click Analyze Image.

The AI model generates a comprehensive markdown report with:

Image Type & Region

Key Findings

Diagnostic Assessment

Patient-Friendly Explanation

Research Context & References

🧾 Example Output
Uploaded: Chest X-ray
Generated Report:

markdown
Copy code
### 1. Image Type & Region
- Modality: X-ray (PA View)
- Region: Chest
- Image quality: Adequate

### 2. Key Findings
- Mild opacity in the left lower lung field
- Possible consolidation – Severity: Mild

### 3. Diagnostic Assessment
- Primary Diagnosis: Early Pneumonia (Confidence: 85%)
- Differential: Atelectasis, Bronchitis

### 4. Patient-Friendly Explanation
The image shows a faint cloudy area in your left lung, which might be a mild infection.  
It’s not severe and can usually be treated with medication.

### 5. Research Context
- [WHO Pneumonia Guidelines](https://www.who.int/)
- [NIH Lung Health Resources](https://www.nih.gov/)
🧩 Requirements
Add the following dependencies to your requirements.txt file:

nginx
Copy code
Flask
groq
markdown
markupsafe
werkzeug
Then install them:

bash
Copy code
pip install -r requirements.txt
🛡️ Security & Privacy
Files are securely uploaded using Flask’s secure_filename()

Uploaded images are stored temporarily in /uploads

API keys are not saved — used only for the current request

🧠 Future Enhancements
🔗 Real PubMed or DuckDuckGo medical literature integration

🧬 Multi-image analysis and comparison

📄 Downloadable PDF medical reports

🌡️ Heatmap visualization for detected anomalies

👩‍💻 Author
Celine Carvalho
AI & Data Science Enthusiast | Healthcare Innovator

GitHub: @CELINE-CARVALHO

💡 Quick Start Summary
bash
Copy code
# Clone the project
git clone https://github.com/your-username/AI-Medical-Image-Analyzer.git

# Move to project folder
cd AI-Medical-Image-Analyzer

# Create and activate virtual environment
python -m venv venv
source venv/bin/activate     # macOS/Linux
venv\Scripts\activate        # Windows

# Install dependencies
pip install -r requirements.txt

# Run the Flask app
python app.py
Then open your browser and visit:
👉 http://127.0.0.1:5000/

Start analyzing medical images instantly! 🩺✨
