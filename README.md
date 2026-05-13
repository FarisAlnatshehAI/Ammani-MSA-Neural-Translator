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

## 🛠️ How to Run Locally
If you wish to run the GUI on your local machine:
1. Clone this repository.
2. Install dependencies: `pip install -r gui_requirements.txt`
3. Run the Gradio script. The script automatically downloads the LoRA weights from the Hugging Face Hub (`FarisAlnatsheh/arat5-amman-to-msa-lora` & `FarisAlnatsheh/arat5-msa-to-amman-lora`).
