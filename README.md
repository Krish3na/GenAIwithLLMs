GenAI with LLMs - Course Labs and Checkpoints

Summary
- Collection of Coursera labs and supporting artifacts for hands-on exercises using FLAN-T5 and PEFT for dialogue summarization.
- Notebooks cover: prompting and summarization (Week 1), fine-tuning and PEFT (Week 2), and reinforcement learning + detoxification (Week 3).

Contents (top level)
- `Coursera 3S1KKBS61GZR.pdf`, `W1.pdf`, `W2.pdf`, `W3.pdf` - course materials and lecture notes.
- `Week1-Lab/` - notebook and resources for prompt-engineering and dialogue summarization examples.
- `Week2-Lab/` - fine-tuning notebook, dataset, and model checkpoints (FLAN full checkpoint and PEFT adapters).
- `Week3-Lab/` - notebook that fine-tunes FLAN-T5 with RL (PPO) and PEFT to reduce toxicity in generated summaries.

Week1-Lab/
- `Lab_1_summarize_dialogue.ipynb`
  - Guided notebook for dialogue summarization using FLAN-T5.
  - Shows zero-shot, one-shot and few-shot prompts and includes environment setup and pip install commands.

Week2-Lab/
- `Lab_2_fine_tune_generative_ai_model.ipynb`
  - Full fine-tuning and PEFT workflow for dialogue summarization. Includes dataset loading, preprocessing, training, and ROUGE evaluation.
- `data/dialogue-summary-training-results.csv`
  - Results table comparing human baseline, original model, instruction-tuned model and PEFT model summaries. Columns: `human_baseline_summaries`, `original_model_summaries`, `instruct_model_summaries`, `peft_model_summaries`.
- `flan-dialogue-summary-checkpoint/`
  - Contains a FLAN-T5 base checkpoint (model files like `pytorch_model.bin`, `config.json`, generation and trainer artifacts). `config.json` shows this is a T5-based summarization config (task-specific params include summarization defaults).
- `peft-dialogue-summary-checkpoint-local/` and `peft-dialogue-summary-checkpoint-from-s3/`
  - PEFT/LoRA adapter artifacts and tokenizers. `adapter_config.json` indicates LoRA settings (r=32, lora_alpha=32, lora_dropout=0.05), target modules q and v, and `task_type` SEQ_2_SEQ_LM.

Week3-Lab/
- `Lab_3_fine_tune_model_to_detoxify_summaries.ipynb`
  - Notebook that demonstrates using a hate-speech reward model and PPO (via `trl`) to reduce toxicity in summaries. Also shows PEFT integration and evaluation.

Notes on environment and running the notebooks
- Recommended: Python 3.9/3.10+, GPU if you intend to fine-tune models. Notebooks include pip install commands for required packages: `datasets`, `transformers`, `torch` (specific versions), `evaluate`, `rouge_score`, `peft`, `trl` (Week 3 uses TRL). Check the top cells of each notebook for exact version pins.
- Notebooks assume a fairly large instance (notebooks include a check for 8 vCPUs and ~32 GiB RAM). If you run training, ensure enough CPU/RAM or use a machine with GPU and adequate VRAM.
- Tokenizers and PEFT adapters are included in their respective folders; to load a PEFT adapter use `peft` utilities (see lab notebooks).

Files to be careful with
- Large binary/model files are present (`pytorch_model.bin`, `adapter_model.bin`, `optimizer.pt`). These are large and will increase repo size if committed to GitHub. If you plan to push model binaries to a GitHub repo, consider using Git LFS or storing checkpoints in external storage (S3, Hugging Face Hub) and keep only small adapter files or pointers in Git.

How I prepared this README
- I inspected the notebooks and a few config files (`config.json`, `adapter_config.json`) and the results CSV to extract concise descriptions of what each item contains.

Next steps and push note
- I can commit this README to the local repository and push to the remote URL you provided: `https://github.com/Krish3na/GenAIwithLLMs.git`.
- Pushing requires valid git credentials from your environment (SSH key or username/PAT). If you want, I will attempt to commit and push now and report the result. If credentials are not available, I will provide the exact commands and a short troubleshooting note.

Contact / author notes
- If you want the README expanded (usage examples, explicit pip install list, or a short quickstart), tell me which items to expand and I will update the file.
