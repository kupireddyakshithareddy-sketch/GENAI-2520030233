# Week 10 -- Transformer Model Comparison

## Experiment Title

**BERT vs GPT-2 vs FLAN-T5: Transformer Comparison**

## Aim

To compare three transformer architectures --- BERT, GPT-2, and FLAN-T5
--- by performing fill-in-the-blank, sentence continuation, and text
summarization tasks.

## Models Used

  --------------------------------------------------------------------------
  Model                      Architecture            Main Purpose
  -------------------------- ----------------------- -----------------------
  BERT (`bert-base-uncased`) Encoder-only            Understands context and
                                                     predicts masked words

  GPT-2 (`gpt2`)             Decoder-only            Generates and continues
                                                     text

  FLAN-T5                    Encoder-Decoder         Follows instructions
  (`google/flan-t5-small`)                           and generates text
  --------------------------------------------------------------------------

## Technologies Used

-   Python
-   Jupyter Notebook
-   Hugging Face Transformers
-   SentencePiece
-   PyTorch (used by the model implementation)

## Installation

Install the required libraries:

``` bash
pip install transformers sentencepiece torch
```

## Tasks Performed

### Task A: Fill in the Missing Word

Input: `The student studied hard for the ____.`

-   **BERT:** Predicts likely missing words using its
    masked-language-model capability.
-   **GPT-2:** Continues the given text by predicting the next tokens.
-   **FLAN-T5:** Follows the instruction to fill in the blank.

### Task B: Continue the Sentence

Input: `Artificial Intelligence is transforming education because`

-   **BERT:** The notebook explains that standard BERT is not designed
    for open-ended text generation.
-   **GPT-2:** Generates a continuation of the sentence.
-   **FLAN-T5:** Follows the instruction and generates a continuation.

### Task C: Summarization

A paragraph about how AI supports teachers and students is provided.

-   **BERT:** The notebook notes that standard BERT is not a
    text-summarization generator.
-   **GPT-2:** Attempts to produce a summary through text generation.
-   **FLAN-T5:** Performs summarization using an instruction-based
    prompt.

## How to Run

1.  Clone or download this repository.
2.  Open the `Week10.ipynb` notebook in Jupyter Notebook or Google
    Colab.
3.  Install the required dependencies.
4.  Run the notebook cells in order.
5.  Wait for the pretrained models to download and load.
6.  Observe and compare the outputs for all three tasks.

## Expected Outcome

The experiment demonstrates the differences between encoder-only,
decoder-only, and encoder-decoder transformer models. BERT is suitable
for masked-word prediction, GPT-2 for text generation, and FLAN-T5 for
instruction-based tasks such as sentence continuation and summarization.

## Conclusion

BERT, GPT-2, and FLAN-T5 have different capabilities because of their
architectures and training objectives. The experiment shows that the
choice of transformer model depends on the task being performed.

## Repository File

-   `Week10.ipynb` -- Jupyter Notebook containing the implementation and
    comparison.
