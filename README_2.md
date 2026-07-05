# 📨 AI Support Ticket Router (NLP Classification)
**Future Interns - Machine Learning Internship (Task 2)**

## 💡 The Problem: The Customer Support Bottleneck
If you have ever submitted a customer support ticket and waited 3 days for a reply, you have experienced the support bottleneck. In modern software and IT companies, support teams are flooded with hundreds of emails a day. 

Before a human can even start fixing a problem, someone has to read the ticket, figure out what it's about, and manually assign it to the right department (e.g., Billing, Hardware, Software). This manual sorting is a massive waste of human hours and delays critical fixes.

## 🚀 The Solution
This project automates the triage process. Using Natural Language Processing (NLP), I built a Machine Learning system that actually "reads" incoming support tickets, understands the context of the user's problem, and instantly routes it to the correct department category. 

## 🛠️ Tech Stack & Tools
* **Environment:** Kaggle Native Notebook (Python)
* **Dataset:** Real-world IT Service Ticket Classification Dataset
* **NLP Techniques:** Text Preprocessing (Regex), Stopword Removal, TF-IDF Vectorization
* **Algorithm:** Support Vector Machine (`LinearSVC`) via Scikit-learn
* **Data Visualization:** Matplotlib & Seaborn (Confusion Matrices)

## ⚙️ How It Works (Under the Hood)
Machine Learning models can't actually read English; they only understand math. Here is how I bridged that gap:
1. **Text Cleaning:** The raw ticket text is stripped of punctuation, weird formatting, and converted to lowercase.
2. **TF-IDF Vectorization:** (Term Frequency-Inverse Document Frequency). This turns the text into numerical arrays. It doesn't just count words; it weighs them. A common word like "the" gets a low score, but a rare, specific word like "password" or "crashed" gets a high score.
3. **LinearSVC (Support Vector Classifier):** Once the text is math, this highly powerful algorithm draws mathematical boundaries between different types of issues, learning exactly what a "Hardware" problem looks like compared to a "Billing" problem.

## 📊 Model Performance & Data Strategy
*Note on Data:* I initially tested this pipeline on a synthetic dataset, which yielded poor results (~20% accuracy) due to a lack of genuine mathematical correlation between the text and labels. **To build a production-ready model, I pivoted to a real-world IT service dataset.** By using real human data and upgrading the algorithm to a `LinearSVC`, the model's accuracy skyrocketed. 

*(The confusion matrix below demonstrates the model's high accuracy, indicated by the strong diagonal line showing that predicted categories perfectly match the actual categories).*

![NLP Ticket Dashboard](nlp_ticket_dashboard_high_accuracy.png)

## 📈 Executive Business Impact
This tool acts as an automated AI dispatcher. Here is why a Tech Founder, IT Manager, or Support Lead would want to deploy this system today:

1. **Zero-Delay Routing:** Tickets bypass the general inbox and are instantly placed in the queue of the correct specialized agent. A server outage goes straight to DevOps; an invoice question goes straight to Finance. Time-to-resolution drops dramatically.
2. **Eliminating "Busywork":** Support agents no longer have to spend the first two hours of their shift acting as human mail-sorters. They spend 100% of their time actually solving customer problems.
3. **Frictionless Scaling:** As a company grows from 1,000 to 10,000 customers, ticket volume scales up. This automated triage process allows a business to scale its customer base without needing to blindly hire more support staff just to sort emails.