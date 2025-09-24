# Poetry Dataset (Train/Test Split)

This repository contains two JSON files derived from the [Hugging Face Poetry Foundation dataset](https://huggingface.co/datasets/merve/poetry/viewer/default/train?p=2&views%5B%5D=train).

## 📂 Files

- **`poetry_train.json`**  
  - Contains the training set.  
  - Each entry is formatted with three fields:  
    ```json
    {
      "instruction": "Here is the first line of an English poem. Please complete the poem.",
      "input": "<first line of the poem>",
      "output": "<the rest of the poem in one line, with line breaks replaced by spaces>"
    }
    ```

- **`poetry_test.json`**  
  - Contains the testing set (30 randomly selected entries).  
  - Each entry is formatted with only two fields (no `output`):  
    ```json
    {
      "instruction": "Here is the first line of an English poem. Please complete the poem.",
      "input": "<first line of the poem>"
    }
    ```

## 🔀 Data Split

- **Training set**: All poems except for 30 randomly selected entries.  
- **Testing set**: 30 poems removed from the training set to avoid overlap.  

The testing set is designed for evaluating model performance by prompting with only the first line of a poem and checking whether the model can generate the rest.

## 📖 Source

The original dataset comes from **[Poetry Foundation on Hugging Face Datasets](https://huggingface.co/datasets/merve/poetry/viewer/default/train?p=2&views%5B%5D=train)**, which includes thousands of English poems with metadata (title, poet, tags, and poem content).
