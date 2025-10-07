ChatRec — Offline Chat-Reply Recommendation System
==================================================

**Project GitHub Repository:** 🔗 https://drive.google.com/file/d/1QlAVWpLfYcdVfbuizBDCUahVyjfqy_6g/view?usp=drive_link

Files to submit:
- ChatRec_Model.ipynb
- Report.pdf
- Model.joblib
- ReadMe.txt

---

## Environment
- **Python:** 3.10+
- **Required libraries:** transformers, torch, numpy, pandas, scikit-learn, nltk, rouge-score, joblib
- **Note:** The evaluation environment will have preloaded HF weights and **no internet access**.

---

## Quick Run Instructions

1.  **Data Setup:** Put `userA_chats.csv` and `userB_chats.csv` at `/Desktop/Dataset/` (or update the `DATA_DIR` path in the notebook to your actual location).
2.  **Open Notebook:** Open `ChatRec_Model.ipynb` in Jupyter.
3.  **Data Inspection:** Inspect data cells to ensure columns match your CSV schema. If the schema differs, update the column names (`conversation_id`, `message`, `timestamp`) in the notebook accordingly.
4.  **Training (Optional):** To train, uncomment the `trainer.train()` cell and run it. Training logs will be saved under `./submission_output/gpt2-chatrec`.
    * *Note:* For a smaller compute budget, consider freezing the base model and fine-tuning a lightweight adapter.
5.  **Evaluation:** After training (or loading a pre-trained model), run the evaluation cells to produce generation examples and metrics.
6.  **Save Model:**
    - `trainer.save_model("./submission_output/final_model")`
    - `tokenizer.save_pretrained("./submission_output/final_model")`
    - The `joblib` dump is already included in the notebook to produce **Model.joblib**.
7.  **Submission:** Copy the folder `[your_registered_email_id]/` to the pen drive as required.

---

## Notes
- If a GPU is available, training will use `fp16` if supported.
- If memory issues occur, reduce `BATCH_SIZE` and `MAX_LENGTH`.

---

