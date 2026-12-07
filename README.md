
# Development and Deployment of a 'Chat with LLM' Application Using the Gradio Blocks Framework

## AIM:
To design and deploy an interactive Chat with LLM application using the Gradio Blocks framework. The application allows users to enter prompts, communicate with a Large Language Model (LLM), and receive AI-generated responses through a user-friendly web interface.

## PROBLEM STATEMENT:
To develop a web-based Chat with LLM application that accepts user input, sends the prompt to a pre-trained FalconLM-Instruct model hosted on Hugging Face, generates responses using the Hugging Face Text Generation API, and displays the generated output through an interactive Gradio interface.

## DESIGN STEPS:

### STEP 1:
Import the required Python libraries such as os, requests, gradio, json, and text_generation. Load the environment variables using dotenv and retrieve the Hugging Face API key and model endpoint.

### STEP 2:
Create a Hugging Face Text Generation Client using the API key and model endpoint. Define a function to accept the user's prompt and maximum number of new tokens, generate a response using the FalconLM-Instruct model, and return the generated text.

### STEP 3:
Create an interactive interface using the Gradio Blocks framework. Add a textbox for entering prompts, a slider to control the maximum number of generated tokens, and an output textbox to display the response. Launch the application on the specified server port.

## PROGRAM:

```python
import os
import gradio as gr
from dotenv import load_dotenv, find_dotenv
from text_generation import Client

# Load environment variables
_ = load_dotenv(find_dotenv())

# Get Hugging Face API key
hf_api_key = os.environ['HF_API_KEY']

# Create Hugging Face client
client = Client(
    os.environ['HF_API_FALCOM_BASE'],
    headers={"Authorization": f"Basic {hf_api_key}"},
    timeout=120
)

# Function to generate response
def generate(input, slider):
    output = client.generate(
        input,
        max_new_tokens=slider
    ).generated_text
    return output

# Create Gradio interface
demo = gr.Interface(
    fn=generate,
    inputs=[
        gr.Textbox(label="Prompt"),
        gr.Slider(
            label="Max new tokens",
            value=20,
            maximum=1024,
            minimum=1
        )
    ],
    outputs=gr.Textbox(label="Completion")
)

# Launch application
gr.close_all()
demo.launch(
    share=True,
    server_port=int(os.environ['PORT1'])
)
```

## OUTPUT:

<img width="1081" height="966" alt="image" src="https://github.com/user-attachments/assets/cb3f11d8-45dc-4cd2-92c8-b08238c6b8eb" />

## RESULT:

Thus, the Chat with LLM application was successfully developed using Python, Hugging Face FalconLM-Instruct, and Gradio. The application accepts user prompts, generates AI-based responses, and displays them through an interactive web interface.
