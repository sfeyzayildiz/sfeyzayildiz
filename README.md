## Sümmeyye Feyza Yıldız

Physics Engineering student at İstanbul Medeniyet University, working on data and AI.

[LinkedIn](https://www.linkedin.com/in/feyza-yildiz) · [Kaggle](https://www.kaggle.com/feyzayildizz) · Istanbul

---

### Projects

| Project | What it does | Measured result |
|---|---|---|
| [**Defence and aviation MT**](https://github.com/sfeyzayildiz/defence-aviation-mt) | Turkish–English machine translation for defence and aviation abstracts: LoRA fine-tuning, retrieval with a local LLM and a count of critical errors (numbers, percentages, units, acronyms) | LoRA raised BLEU from 37.7 to 40.0; confirmed critical errors showed no significant change (4.1% → 5.1%), but all flagged errors rose significantly (5.2% → 7.1%) |
| [**KAP Triage**](https://github.com/sfeyzayildiz/kap-triage) | A local LLM system that reads one type of Borsa İstanbul disclosure (new contracts, orders, tenders), checks the amounts and sends unclear items to a person | 1 silent amount or currency error in 100 unseen disclosures (95% upper bound 4.7%); 11 of the 100 went to a person (22–26% of 50 newer ones with the full pipeline) |
| [**Mahmutbey traffic forecast**](https://github.com/sfeyzayildiz/mahmutbey-traffic-forecast) | Hourly traffic speed forecasts 1–3 h ahead for an Istanbul junction, from IBB open data | MAE 2.72 km/h one hour ahead and 3.32 three hours ahead (seasonal baseline 4.62); 90% intervals cover 90–91% after calibration |
| [**Akbank ML Bootcamp**](https://github.com/sfeyzayildiz/Akbank-Makine-Ogrenmesi-Bootcamp) | My first ML project: income classification on the UCI Adult data | 8 models compared; XGBoost best at 0.866 cross-validated accuracy (always guessing the larger class gives about 0.75) |

In the translation project, an error is "confirmed" when the reference translation has the missing item. Fixing the input punctuation cut the confirmed errors of the base model from 4.1% to 2.1%. This is exploratory: I found the problem on the same test set, and almost all of the gain comes from sentences with a long dash.

KAP Triage is a research prototype, not in live use. It was selected as one of five final projects awarded internship support in the BTK Akademi AI workshop (Dec 2026). The traffic forecast has a [demo](https://mahmutbey-traffic.streamlit.app) that replays the test period; it may need a minute to wake up.

### Tools

Python · pandas · SQL (DuckDB) · scikit-learn · XGBoost · PyTorch · Hugging Face (Transformers, PEFT/LoRA) · sentence-transformers · FAISS · RAG · Ollama · LangGraph · TensorFlow · MLflow · FastAPI · Docker · Git · GitHub Actions
