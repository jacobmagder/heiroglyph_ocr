# Egyptian Hieroglyph OCR

A machine learning pipeline and Optical Character Recognition (OCR) tool capable of translating ancient Egyptian hieroglyphs from images. 

Leveraging a fine-tuned ResNet18 convolutional neural network (CNN), this project classifies hierarchical crops of images into 1,072 distinct hieroglyphic Gardiner categories. This enables the transcription of ancient texts into digital character mappings.

## Project Structure

- `setup_and_train.ipynb`: A streamlined Codespace-friendly notebook used to configure datasets, load dataloaders, configure the ResNet18 model, and execute the PyTorch training loop to generate model weights.
- `hiero_ocr_notebook.ipynb`: The primary exploration notebook containing full pipeline logic from original synthetic dataset rendering, augmentations, evaluation loops, and predictions metrics.
- `NotoSansEgyptianHieroglyphs-Regular.ttf`: The required font file used during dataset generation and character mapping.
- `hiero_resnet18.pth`: The trained PyTorch model weights (Saved after running `setup_and_train.ipynb`).

## Future Roadmap

The end-goal of this repository is to deploy a live, interactive artificial intelligence web application (using Streamlit or Gradio) hosted on **Hugging Face Spaces**. 
Users will be able to upload photos of Egyptian texts, where the app will segment the hieroglyphs, predict their respective Gardiner codes via the trained PyTorch model, and transcribe them to the screen!

## Setup and Usage

If you intend to run or retrain the model natively using GitHub Codespaces or a local Jupyter environment:

1. Verify that your machine has the necessary prerequisites (ie. PyTorch, TorchVision).
2. Load the class mappings from the generated dataset.
3. Open `setup_and_train.ipynb`.
4. Run the training loop!
