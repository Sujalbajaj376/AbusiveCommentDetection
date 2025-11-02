# Abusive Comment Detection

This project implements a multi-lingual abusive comment and hate speech detection system using transformer models. The implementation leverages the OLID multi-lingual hate speech dataset to explore different transformer models with the aim of determining the most effective method for hate speech detection across multiple languages. The approach uses a multi-lingual transformer model known as XLM-RoBERTa, as well as specialized BERT models pretrained for individual languages.

## Repository

GitHub: https://github.com/Sujalbajaj376/AbusiveCommentDetection

## Per-language pre-trained BERT models for hate speech detection

## **Requirements:**

Install the required dependencies using:

```bash
pip install -r requirements.txt
```

Or manually install:
```
torch==1.10.2
transformers==4.18.0
pandas
scikit-learn
numpy
```

## **Training:**

****For subtask A:****
Navigate to the `/notebooks` folder and run `run_train.ipynb`. Make sure the data path and python file path are correctly specified.

In general, to run the training script from a terminal window, the following syntax can be used:

    python bert_finetune.py \
    --language 'english' \
    --logs_dir 'PATH_TO_LOGS' \
    --batch_size 64 \
    --learning_rate 2e-5 \
    --weight_decay 1e-2 \
    --epochs 50

****For subtasks B & C:****
Navigate to the `/notebooks` folder and run `run_train_olid_subtask_b_c.ipynb`. Make sure the data path and python file path are correctly specified.

In general, to run the training script from a terminal window, the following syntax can be used:
NOTE: For training on subtask C, simply replace `subtask_b` below with `subtask_c`.

    python bert_finetune_OLID.py \
    --language 'english' \
    --logs_dir 'PATH_TO_LOGS' \
    --batch_size 64 \
    --learning_rate 2e-5 \
    --weight_decay 1e-2 \
    --epochs 50 \
    --subtask 'subtask_b'

## **Evaluation:**

Navigate to the `/notebooks` folder and run `error_analysis.ipynb`. Make sure the data path and python file path are correctly specified.

In general, to run the evaluation script from a terminal window, the following syntax can be used:

    python bert_finetune_OLID_error_analysis.py \
    --language 'english' \
    --ckpt_loc 'PATH_TO_SUBTASK_MODEL_CHECKPOINT'
    --subtask 'subtask_a'
## **Model Checkpoints:**

Fine-tuned model checkpoints can be saved during training using the `--logs_dir` parameter. The checkpoints will be stored in the specified directory structure organized by language and subtask.
