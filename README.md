# HDFC Fraud Alert System 🔒

The HDFC Fraud Alert System is an AI-driven voice application designed to simulate an urgent security intervention for suspicious banking activity. Acting as a Senior Fraud Analyst, the system guides users through a secure identity verification process before discussing sensitive transaction details.

## 🚀 Features

* **Secure Identity Verification**: Implements a strict security gate that requires users to provide the last 4 digits of their card before proceeding.
* **Urgent Voice Interaction**: Uses an authoritative, professional voice ("Marcus" with "Promo" style) to convey the seriousness of the fraud alert.
* **Transaction Authorization**: Once verified, the system presents suspicious transaction details (e.g., amount, merchant) and allows the user to mark them as 'safe' or 'fraudulent'.
* **Live Security Dashboard**: Features a high-stakes UI that visually tracks identity verification (Pending/Verified) and case status (Open/Blocked/Cleared).
* **Automated Case Management**: Automatically updates the status of alerts in a local database (`suspicious_transactions.json`) based on the outcome of the call.

## 🛠️ Tech Stack

### Backend

* **Framework**: FastAPI.
* **Reasoning Engine**: Google Gemini 2.0 Flash for analyst logic and protocol enforcement.
* **STT**: AssemblyAI for real-time transcription of user responses.
* **TTS**: Murf AI for generating high-quality, authoritative voice responses.
* **Environment**: Python-dotenv for secure API key management.

### Frontend

* **UI/UX**: HTML5 and Tailwind CSS, utilizing a banking-themed design with status badges and pulse alerts.
* **Logic**: Vanilla JavaScript for handling MediaRecorder API and state synchronization.
* **API Client**: Axios for backend communication.

## 📂 Project Structure

```text
├── backend/
│   ├── main.py                    # Entry point for the FastAPI server
│   ├── routes.py                  # Fraud analyst logic and security gates
│   ├── suspicious_transactions.json # Database for active fraud alerts
│   ├── models.py                  # Pydantic models for API requests
│   └── requirement.txt            # Python dependencies
├── frontend/
│   ├── index.html                 # HDFC-branded analyst dashboard
│   ├── index.js                   # Recording logic and security UI updates
│   └── package.json               # Frontend dependencies
└── .env                           # API keys (Google, AssemblyAI, Murf)

```

## ⚙️ Setup & Installation

### Backend

1. Navigate to the `backend` directory.
2. Install dependencies:
```bash
pip install -r requirement.txt

```


3. Create a `.env` file with your credentials:
```env
GOOGLE_API_KEY=your_gemini_key
ASSEMBLYAI_API_KEY=your_assemblyai_key
MURF_AI_API_KEY=your_murf_key

```


4. Launch the backend:
```bash
python main.py

```



### Frontend

1. Navigate to the `frontend` directory.
2. Install required packages:
```bash
npm install

```


3. Open `index.html` via a local server.

## 📖 How to Use

1. **Connect**: Click "Connect to Fraud Dept." to receive an urgent greeting identifying the suspicious case.
2. **Verify**: When prompted, speak the last 4 digits of the card mentioned by the agent.
3. **Review**: If verification is successful, Marcus will read the transaction details (e.g., ABC Industry for ₹45,000) and ask for authorization.
4. **Resolve**: Confirm if the transaction was yours. The dashboard will update the case status, and the database will be marked accordingly.
