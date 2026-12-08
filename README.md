# conversational-ai-dialogue-analytics
Conversational AI &amp; Customer Dialogue Analytics case study analyzing 3,500 banking chatbot sessions using SQL, Python, TF-IDF, and K-Means clustering to uncover journey friction and new intents.
<img width="1584" height="1080" alt="banking_concersational_ai_analytics" src="https://github.com/user-attachments/assets/34080a0e-a49d-43f0-8007-23cf67f5ac26" />

=== NEW INTENT DISCOVERY (FALLBACK CLUSTERING) ===

Cluster 1 | Volume: 68 sessions (15.0% of fallbacks)
  Top Keywords     : statement, need, unrecognized charge, unrecognized, charge
  Sample Utterances: ['I need a debt-free closure letter for my paid loan', 'I need a stamped bank statement for my Schengen visa']

Cluster 2 | Volume: 307 sessions (67.6% of fallbacks)
  Top Keywords     : pay, wallet, card, wallet tokenization, failing
  Sample Utterances: ['Can I use my phone NFC to pay at POS terminals?', 'Why was my payment to Binance blocked?']

Cluster 3 | Volume: 31 sessions (6.8% of fallbacks)
  Top Keywords     : ticket, track fraud, track, fraud investigation, investigation
  Sample Utterances: ['Where can I track my fraud investigation ticket?']

Cluster 4 | Volume: 48 sessions (10.6% of fallbacks)
  Top Keywords     : account, ing, buy, buy bitcoin, ing account
  Sample Utterances: ['Can I buy Bitcoin through my ING account?', 'Download official account balance document for embassy']
