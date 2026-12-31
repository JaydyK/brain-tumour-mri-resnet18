# Brain tumour MRI classifier (practice project)

ResNet18 that sorts MRI slices with a known tumour into meningioma, glioma or pituitary.
Not a diagnostic tool.

**For learning only.** My next study, primary CNS lymphoma (PCNSL) against glioma, is separate:
I will do it and write it myself.

- Split by patient (70/15/15, seed 42)
- Test accuracy 92.7% (95% CI 86.0% to 97.4%, patient bootstrap)
- Glioma sensitivity 93.1% (95% CI 81.3% to 100.0%)
- Grad-CAM pointing game 21.1%, against 18.0% for a fixed centre point, so this is
  weak evidence that the model looks at the tumour
- The test set was scored twice (first run and this rerun, same method); numbers are from the rerun

## Run
Open `glioma_full_run.ipynb` in Google Colab, choose a T4 GPU, Run all.

## Data
Jun Cheng brain tumour dataset, via Hugging Face `chehablab/JCBTD`, CC BY 4.0.

## AI assistance
The code and write-up for this practice project were drafted with Claude (Anthropic).
