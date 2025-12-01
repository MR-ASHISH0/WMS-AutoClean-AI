📦 WMS AutoClean AI
AI-driven Multi-Agent System for SKU/MSKU Cleaning, Normalization & Mapping

🚀 WMS AutoClean AI is a powerful automation tool designed to clean messy SKU data, normalize product attributes, detect data quality issues, and intelligently generate MSKU groupings using Google Gemini AI.
This solution is ideal for Warehouses, Retail, FMCG distributors, Inventory teams, and Supply Chain systems handling inconsistent or duplicate product data.

🧠 Key Features
Feature	Description
Multi-Agent System	Ingestion + Cleaning + LLM Mapping + Validation + Reporting + Audit
Gemini AI Integration	Automatically infers product similarity & MSKU grouping
Automatic Data Cleaning	Normalizes units, trims strings, removes duplicates
Rule-based Validation	Detects negative quantities, missing SKUs, etc.
Issues & Audit Logging	Full traceability for every pipeline run
Exportable CSV Reports	Cleaned data + issues report
Fully Local Execution	Runs on PC or Kaggle
Production-Ready Architecture	Modular & extensible


🏗 Architecture Diagram


 +--------------------+
 |   IngestionAgent   |  -> Load CSV
 +--------------------+
            |
 +--------------------+
 |   CleaningAgent    |  -> Normalize fields, remove duplicates
 +--------------------+
            |
 +--------------------+     (Gemini AI / fallback)
 |   MappingAgent     |  -> Generate MSKU
 +--------------------+
            |
 +--------------------+
 |  ValidationAgent   |  -> Check business rules
 +--------------------+
            |
 +--------------------+
 |  ReportingAgent    |  -> Output cleaned CSV + issues CSV
 +--------------------+
            |
 +--------------------+
 |   AuditAgent       |  -> Append audit log
 +--------------------+


📂 Folder Structure

WMS-AUTOCLEAN-AI/
│
├── main.py
│
├── raw_skus.csv
├── cleaned_skus.csv
├── issues_report.csv
├── audit_log.json
│
└── README.md 


⚙ Installation & Setup
1️⃣ Clone Repository
git clone https://github.com/your-username/WMS-AutoClean-AI.git
cd WMS-AutoClean-AI

2️⃣ Install Dependencies
pip install -r requirements.txt

3️⃣ Add Gemini API Key

Edit main.py at the top:

API_KEY = "YOUR_GEMINI_API_KEY"


Get your key from:
🔗 https://aistudio.google.com/app/apikey

4️⃣ Run the Project
python main.py

✨ Example Output
=== FINAL SUMMARY ===
{'input_rows': 5, 'cleaned_rows': 5, 'issues_count': 1}

=== CLEANED DATA (HEAD) ===
       sku        product_name   brand   quantity   msku
0    SKU001      Tata Salt 1kg    Tata    100     tata-salt-1kg
1    SKU002      Tata salt 1Kg    Tata    50      tata-salt-1kg
...

📜 Requirements
pandas
google-generativeai


Generate via:

pip freeze > requirements.txt

🏆 Kaggle Submission

This project is submitted as part of:
Kaggle Agents Intensive Capstone Competition
Track: Enterprise Agents / Agents for Business Automation

🌟 Future Enhancements

Vector similarity search for large-scale MSKU clustering

Web UI with Drag-drop CSV uploads

Cloud deployment using FastAPI & Firebase

Real-time audit dashboard

🤝 Contributing

Pull requests and suggestions are welcome!
If you like this project, ⭐ star the repo!

📧 Contact

Ashish Saini
Full-stack MERN & AI Engineer
📩 Email: your-email@example.com

🔗 LinkedIn: https://www.linkedin.com/in/ashish-saini-1259812a6

🔗 Kaggle: https://www.kaggle.com/ashishsaini7777

💖 Acknowledgements

Special thanks to Kaggle, Google Gemini, and the AI developer community.