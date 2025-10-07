ChatRec — Offline Chat-Reply Recommendation System
==================================================

Files to submit:
- ChatRec_Model.ipynb
- Report.pdf
- Model.joblib
- ReadMe.txt

Environment:
- Python 3.10+
- Required libraries: transformers, torch, numpy, pandas, scikit-learn, nltk, rouge-score, joblib
- The evaluator's environment will have preloaded HF weights and no internet.

Quick run instructions:
1. Put userA_chats.csv and userB_chats.csv at /Desktop/Dataset/ (or change DATA_DIR in notebook).
2. Open ChatRec_Model.ipynb in Jupyter.
3. Inspect data cells to ensure columns match your CSV schema. If schema differs, update `conversation_id`, `message`, `timestamp` column names in the notebook.
4. To train: uncomment `trainer.train()` cell and run. Training logs will be saved under ./submission_output/gpt2-chatrec.
5. After training, run evaluation cells to produce generation examples and metrics.
6. Save model:
   - trainer.save_model("./submission_output/final_model")
   - tokenizer.save_pretrained("./submission_output/final_model")
   - joblib dump is already included to produce Model.joblib
7. Copy the folder `[your_registered_email_id]/` to the pen drive as required.

Notes:
- If GPU is available, training will use fp16 if supported.
- If memory issues occur, reduce BATCH_SIZE and MAX_LENGTH.
- For a smaller compute budget, consider freezing the base model and fine-tuning a lightweight adapter.

Contact:
- [Your Name / Email]
