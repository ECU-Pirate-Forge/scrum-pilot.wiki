1. Download and Install Ollama

Navigate to https://ollama.com/
 in your web browser.

Click Download Ollama.

Select your operating system (Windows, macOS, or Linux).

Download and run the installer.

Complete the installation process.

Example Download Screen
<img width="537" height="510" alt="download" src="https://github.com/user-attachments/assets/0744f4a6-e308-403c-8273-6470e035ef3f" />

2. Select OS and Install

Choose your operating system and complete installation.
<img width="588" height="503" alt="os-selection" src="https://github.com/user-attachments/assets/0c69c8a3-92d4-4a2b-a5d2-27dd619f2bad" />

3. Download a Model

Launch the Ollama application.

Select a model from the dropdown (e.g., gemma3, llama3).

Submit your first prompt.

The model will automatically download on first use.
<img width="1306" height="940" alt="model-download" src="https://github.com/user-attachments/assets/fe4dc0cd-7a36-4f4f-833e-e4bb13009682" />
<img width="823" height="911" alt="downloading" src="https://github.com/user-attachments/assets/8a03f683-6f0b-4984-9003-278939f2dc7f" />

4. Default Ollama Configuration

Default Port: 11434

Base URL: http://localhost:11434/

Generate Endpoint: http://localhost:11434/api/generate

5. Testing with Postman

Open Postman.

Create a new request.

Set the method to POST.

Set the URL to: http://localhost:11434/api/generate

Add a header: 
<html><body>
<!--StartFragment--><html><head></head><body>
Key | Value
-- | --
Content-Type | application/json

</body></html><!--EndFragment-->
</body>
</html>

Go to Body → raw → JSON.

Include model, prompt, and stream fields in the JSON body.
{
  "model": "llama3",
  "prompt": "Your prompt text here.",
  "stream": false
}

<img width="1151" height="574" alt="Postman-Setup01" src="https://github.com/user-attachments/assets/cebf7583-d2a8-4d0a-934c-3d0b6f664194" />
<img width="1141" height="623" alt="Postman-Setup02" src="https://github.com/user-attachments/assets/1b9d8017-9c5a-446b-9d26-c731a04aebf0" />

6. ScrumPilot Integration Notes

ScrumPilot is currently configured with the base URL: http://localhost:11434/

It can communicate directly with the Ollama instance using: /api/generate

