# 🇯🇴 Ammani-MSA Neural Translator 

A bidirectional Natural Language Processing (NLP) system to translate between Modern Standard Arabic (MSA) and the Jordanian/Ammani dialect. 

## 🚀 Project Overview
This project leverages **AraT5-base** integrated with Parameter-Efficient Fine-Tuning (**PEFT/LoRA**) to achieve high-quality translation while maintaining a lightweight footprint. The application features a dynamic Gradio GUI that switches adapter weights entirely in-memory during inference.

## 🧠 Model Architecture & Training Strategy
The training pipeline was executed in two critical stages to ensure accuracy and prevent catastrophic forgetting:
* **Stage 1 (Base Dialect Learning):** Training on the JODA dataset to understand the fundamental linguistic structure of the Ammani dialect.
* **Stage 2 (Fine-Tuning & Data Mixing):** Focused training using a custom 7K Gold Dataset mixed with Anchor Samples from JODA. This stage drastically reduced hallucinations and improved idiom translation.

### Key Technologies:
* **Base Model:** `UBC-NLP/AraT5-base`
* **Technique:** LoRA (Low-Rank Adaptation)
* **Dynamic Adapter Switching:** Allows loading both directional models (`amman2msa` and `msa2amman`) onto a single base model simultaneously, saving VRAM.
* **Interface:** Gradio 

## 💻 Try the Live Demo
You can test the working prototype directly via this Hugging Face Space (No installation required):
👉 **[Insert Your Hugging Face Space Link Here]**

## 📂 Repository Structure
* `01_MSA_to_Amman_Stage1_Training.ipynb`: Stage 1 training for MSA to Ammani.
* `02_MSA_to_Amman_Stage2_Training.ipynb`: Stage 2 training for MSA to Ammani.
* `03_Amman_to_MSA_Stage1_Training.ipynb`: Stage 1 training for Ammani to MSA.
* `04_Amman_to_MSA_Stage2_Training.ipynb`: Stage 2 training for Ammani to MSA.
* `GUI_App.ipynb`: The dynamic interface code.

## 🚀 Try the Live Demo (Easiest Way)
You can test the model directly in your browser without any installation, setup, or coding. It runs directly on Hugging Face servers:
👉 **[Click Here to Open the Live Demo](https://huggingface.co/spaces/FarisAlnatsheh/Ammani-Translator)**

> ⏳ **Importanat Note:** This live demo is hosted on Hugging Face's free tier servers (CPU basic). Because of this hardware limitation, translating a sentence might take a few seconds (around 5-10 seconds). For much faster, real-time performance, please refer to the **Local** or **Kaggle** execution steps below.


## 🛠️ How to Run Locally
If you wish to run the GUI on your local machine:
1. Clone this repository.
2. Install dependencies: `pip install -r gui_requirements.txt`
3. Run the Gradio script (`GUI_App.ipynb`). The script automatically downloads the LoRA weights from the Hugging Face Hub (`FarisAlnatsheh/arat5-amman-to-msa-lora` & `FarisAlnatsheh/arat5-msa-to-amman-lora`).
4. Execute the cells sequentially. The last cell will generate a public Gradio link (e.g., `https://....gradio.live`); click it to open the interface directly in your browser.

## ☁️ How to Run on Kaggle (No Local Installation)
You can easily test the interface without installing anything on your device by using Kaggle:
1. Download the `GUI_App.ipynb` file from this repository.
2. Open [Kaggle](https://www.kaggle.com/) and create a **New Notebook**.
3. Go to **File -> Import Notebook** and upload the downloaded `GUI_App.ipynb` file.
4. **Hardware Setup:** From the right-hand panel (Session Options), set the Accelerator to **GPU** (e.g., T4x2) for fast response times. If a GPU is unavailable, **CPU** will also work but the translation will take a bit longer.
5. Click **Run All**.
6. Wait a moment, then scroll to the output of the final cell and click the public Gradio link to start using the app.
