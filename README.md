# Egypt Tourism AI Assistant

A multimodal AI web application for Egypt tourism. The system can answer tourism questions about Egyptian landmarks and generate landmark images from prompts such as `generate pyramid image`.

## Project Overview

This project combines two AI models in one simple web assistant:

1. **Tourism Chatbot**
   - Uses a Qwen2.5 language model fine-tuned with LoRA.
   - Answers questions about Egyptian tourism, landmarks, locations, and travel tips.
   - Trained on a handmade text dataset created for this project because a suitable public Egypt tourism chatbot dataset was not available.

2. **Landmark Image Generator**
   - Uses a Conditional GAN model.
   - Generates images for supported Egyptian landmark classes.
   - Trained on the Egypt Landmarks Kaggle dataset.

The frontend is built with **HTML, CSS, and JavaScript**, and the backend API is built with **Python**.

## Features

- Chatbot for Egypt tourism questions.
- Image generation from prompts.
- Automatic prompt routing:
  - Normal questions go to the chatbot.
  - Image requests go to the CGAN model.
- Simple web interface.
- Python API endpoint for frontend integration.
- Dataset fallback answers if the Qwen model cannot be loaded locally.

## Example Prompts

Text questions:

```text
Tell me about the Pyramids of Giza.
Where is Siwa located?
Give me travel tips for Aswan.
Why should I visit the Great Sphinx?
```

Image generation:

```text
generate pyramid image
generate Bent Pyramid image
generate Siwa image
create Temple of Kom Ombo picture
```

## Technologies Used

- Python
- HTML
- CSS
- JavaScript
- PyTorch
- Transformers
- PEFT / LoRA
- Qwen2.5-0.5B-Instruct
- Conditional GAN
- Pillow

## Project Structure

```text
AI_Application_Project/
│
├── app.py
├── requirements.txt
├── README.md
│
├── web/
│   ├── index.html
│   ├── styles.css
│   └── script.js
│
├── data/
│   ├── egypt_tourism_gpt2_plain_text.txt
│   ├── egypt_tourism_finetune_dataset.csv
│   ├── egypt_tourism_finetune_chat_style.jsonl
│   └── egypt_tourism_finetune_gpt2_style.jsonl
│
├── egypt-tourism-qwen-lora/
│   └── egypt-tourism-qwen-lora/
│       ├── adapter_config.json
│       ├── adapter_model.safetensors
│       ├── tokenizer.json
│       ├── tokenizer_config.json
│       └── chat_template.jinja
│
├── egypt_landmarks_cgan/
│   ├── conditional_generator.pth
│   ├── conditional_discriminator.pth
│   ├── cgan_config.json
│   └── class_mapping.json
│
├── AI_App_Chatbot.ipynb
├── AI_App_GAN (1).ipynb
│
├── generated_Great_Pyramid_of_Giza.png
├── generated_Bent_Pyramid.png
├── 1.png
├── 2.png
└── 3.png
```

## Datasets

### 1. Handmade Chatbot Dataset

The chatbot text dataset was created manually for this project. It contains Egypt tourism question-answer examples in formats suitable for fine-tuning and testing.

Dataset files:

- `data/egypt_tourism_gpt2_plain_text.txt`
- `data/egypt_tourism_finetune_dataset.csv`
- `data/egypt_tourism_finetune_chat_style.jsonl`
- `data/egypt_tourism_finetune_gpt2_style.jsonl`

The dataset includes questions such as:

- Tell me about a landmark.
- Where is a landmark located?
- Why should I visit it?
- Give me travel tips.
- Is this place good for tourists?

### 2. Egypt Landmarks Dataset

The CGAN image model was trained on the Egypt Landmarks dataset from Kaggle:

[Egypt Landmarks Dataset on Kaggle](https://www.kaggle.com/datasets/aymanmostafa11/eg-landmarks?resource=download)

This dataset contains images of Egyptian landmarks and was used to train the conditional image generation model.

## Models

### Qwen LoRA Chatbot

Base model:

```text
Qwen/Qwen2.5-0.5B-Instruct
```

Fine-tuning method:

```text
LoRA - Low-Rank Adaptation
```

Saved adapter path:

```text
egypt-tourism-qwen-lora/egypt-tourism-qwen-lora/
```

Important files:

- `adapter_model.safetensors`
- `adapter_config.json`
- `tokenizer.json`
- `tokenizer_config.json`
- `chat_template.jinja`

### Conditional GAN

The CGAN generates images based on landmark class labels.

Saved model/config files:

- `egypt_landmarks_cgan/conditional_generator.pth`
- `egypt_landmarks_cgan/conditional_discriminator.pth`
- `egypt_landmarks_cgan/cgan_config.json`
- `egypt_landmarks_cgan/class_mapping.json`

CGAN configuration:

- Image size: `128 x 128`
- Channels: `3`
- Latent vector size: `128`
- Number of classes: `43`

## How the Application Works

1. The user enters a prompt in the web page.
2. JavaScript sends the prompt to the Python backend API.
3. The backend checks the prompt intent.
4. If the prompt asks for an image, the request is sent to the CGAN model.
5. If the prompt is a question, the request is sent to the Qwen LoRA chatbot.
6. The response is returned to the frontend and displayed in the chat interface.

## API Endpoint

### POST `/api/chat`

Request:

```json
{
  "prompt": "Tell me about the Pyramids of Giza."
}
```

Text response:

```json
{
  "type": "answer",
  "prompt": "Tell me about the Pyramids of Giza.",
  "answer": "The Pyramids of Giza are among Egypt's most famous ancient monuments...",
  "source": "qwen-lora"
}
```

Image response:

```json
{
  "type": "image",
  "prompt": "generate pyramid image",
  "landmark": "Great_Pyramid_of_Giza",
  "image_url": "/generated/Great_Pyramid_of_Giza_1.png",
  "image_base64": "data:image/png;base64,..."
}
```

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
cd YOUR_REPOSITORY_NAME
```

Create and activate a virtual environment:

```bash
python -m venv venv
```

On Windows:

```bash
venv\Scripts\activate
```

On macOS/Linux:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Running the App

Start the backend server:

```bash
python app.py
```

Open the web app in your browser:

```text
http://127.0.0.1:8000
```

Do not open `web/index.html` directly unless the backend server is also running.

## Important Notes About Model Files

Some model files may be too large for normal GitHub upload. If GitHub rejects them, use one of these options:

- Git LFS
- Google Drive
- Hugging Face Hub
- Kaggle Dataset

Recommended large files to host externally if needed:

- `egypt-tourism-qwen-lora/egypt-tourism-qwen-lora/adapter_model.safetensors`
- `egypt_landmarks_cgan/conditional_generator.pth`
- `egypt_landmarks_cgan/conditional_discriminator.pth`

If you host model files externally, add download links here:

```text
Qwen LoRA Adapter: ADD_LINK_HERE
CGAN Generator: ADD_LINK_HERE
CGAN Discriminator: ADD_LINK_HERE
```

## Files Recommended for GitHub

Upload:

- `app.py`
- `requirements.txt`
- `README.md`
- `web/`
- `data/egypt_tourism_gpt2_plain_text.txt`
- `data/egypt_tourism_finetune_dataset.csv`
- `data/egypt_tourism_finetune_chat_style.jsonl`
- `data/egypt_tourism_finetune_gpt2_style.jsonl`
- `egypt_landmarks_cgan/cgan_config.json`
- `egypt_landmarks_cgan/class_mapping.json`
- `AI_App_Chatbot.ipynb`
- `AI_App_GAN (1).ipynb`
- Small demo/result images if needed

Avoid uploading:

- `__pycache__/`
- `generated_images/`
- `cgan_outputs/`
- `*.zip`
- Training checkpoints
- Optimizer/scheduler state files
- Full `data/images/` folder unless you use Git LFS or external hosting

## Suggested `.gitignore`

```gitignore
__pycache__/
*.pyc
venv/
.env

generated_images/
cgan_outputs/
*.zip

egypt-tourism-qwen-lora/**/checkpoint-*/
**/optimizer.pt
**/scheduler.pt
**/rng_state.pth
**/trainer_state.json
**/scaler.pt
**/training_args.bin

data/images/
```

## Notebooks

The project includes two notebooks:

- `AI_App_Chatbot.ipynb`
  - Used for chatbot dataset preparation, Qwen LoRA fine-tuning, and chatbot testing.

- `AI_App_GAN (1).ipynb`
  - Used for Conditional GAN training, class mapping, and generated image testing.

## Results

The project includes result/demo images:

- `1.png`
- `2.png`
- `3.png`
- `generated_Great_Pyramid_of_Giza.png`
- `generated_Bent_Pyramid.png`

These can be used in the GitHub README, project report, or presentation.

## Limitations

- The chatbot quality depends on the handmade dataset size and coverage.
- The CGAN can only generate images for classes included in the trained class mapping.
- Generated images are low-resolution compared with modern diffusion models.
- Some model files may need external hosting because of GitHub file size limits.

## Future Improvements

- Add Arabic language support.
- Add retrieval-augmented generation for more factual answers.
- Add more tourism categories and cities.
- Improve the image generator using a larger dataset or diffusion model.
- Deploy the app online.
- Add user authentication and saved chat history.
- Add maps and location links for landmarks.

## Project Status

Educational AI application prototype.

## License

Add your preferred license here, such as MIT License, if you plan to make the repository public.

## Author

Add your name, student ID, university, and contact information here.
