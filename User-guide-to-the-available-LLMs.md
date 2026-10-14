## Getting the Best Assistant Experience with Newelle

This page explains how to configure Newelle for the best assistant experience based on your needs.
**Note**: Newelle can support basically any LLM provider, officially or through extensions. If you think something is missing, open an issue.

By default, Newelle will use our demo API. It is limited and it's intended use is **only to make new users try out Newelle before configuring**.

**Recommended Providers:**

For a more reliable and personalized experience, we strongly recommend using:

* **A local model:** Ideal for maximum privacy and performance on powerful hardware with dedicated GPUs. [Go to Local Models section](#local-models-1)
* **A provider with an API key:** there are many providers that offer LLM API for free or for very cheap.

Note: Multiple providers give free API Keys that have limits compatible for personal use. [This list contains a lot of Free LLM API providers](https://github.com/cheahjs/free-llm-api-resources).

**If you need a provider that is not in Newelle's list, you can check if there is an extension here**: https://github.com/FrancescoCaracciolo/Newelle-LLMS

**Newelle supports any OpenAI-Compatible provider**. Instructions [here](#open-ai-api)
Here is the list of the supported providers ordered by how recommended they are.

## Ollama Cloud
#### How to get a free API key
1. Go to [https://ollama.com/](https://ollama.com/) and register
2. Go to [Ollama Settings](https://ollama.com/settings) and create a new API Key
<img width="645" height="650" alt="image" src="https://github.com/user-attachments/assets/e6289def-6774-4aec-b7b1-6cc9f4f2db0a" />

3. Click on "Add an API Key"
<img width="645" height="650" alt="image" src="https://github.com/user-attachments/assets/8c87cf64-141c-4c3f-981c-443d3e12edd3" />

4. Give a name to the key, create it and copy it

#### Using Ollama Cloud API Key in Newelle
1. Open Newelle settings.
2. Choose "Ollama Cloud" as the provider. (Click the install button near that row if you have not done so)
3. Paste your Ollama Cloud API key into the "API Key" field.
4. Select the desired model
<img width="571" height="410" alt="image" src="https://github.com/user-attachments/assets/72643057-f942-4d68-9116-870bf00725f6" />

## Groq
#### How to get a free API Key
Groq offers a free API key with generous limits and very fast inference speeds. At the moment, they don't offer many good models, therefore it is not the best option anymore.


1. Visit the Groq console: [Groq Console](https://console.groq.com)
2. Sign up with your email address (verification required).
3. Navigate to the "API Keys" section and click "Create API Key."

![image](https://github.com/user-attachments/assets/b2776da2-ae0b-4c9e-a9d2-b4f46671cbd3)

4. Give your key a name and click "Add."
5. Copy the generated key.

Go in the API Key section, click on "Create API Key" and then give any name to the key. After that, click on add and copy the key that was given to you.

#### Using Groq in Newelle
1. Open Newelle settings.
2. Choose "Groq" as the provider.
3. Paste your Groq API key into the "API Key" field.
4. Select the desired model.

![image](https://github.com/user-attachments/assets/7b8c7197-6262-4353-9352-bd6782eed1dd)
#### Available Models
Groq supports many of the most powerful open source AI models. You can [check the list here](https://console.groq.com/docs/models).

## Local Models
Local models are the **best option for maximum privacy and performance on powerful hardware with dedicated GPUs**. However, they are not recommended for laptops without a dedicated GPU or if you frequently use your device unplugged. Additionally, currently available local models might offer slightly lower quality results compared to cloud-based models.

#### How to use local models in Newelle
1. Open Newelle settings.
2. Choose "Local Model" as the provider.
3. Download a compatible model from the available options.
4. Select the downloaded model.

![image](https://github.com/user-attachments/assets/16abac2d-4dcf-4aff-8530-0958aa7913a9)

Every model has a small description that explains the model characteristics.
You can also use your own `.gguf` files: put them in the custom models folder or configure the additional custom models directory, then refresh the model list. See the [Local Model section](#local-model-llamacpp).

## Gemini
Google Gemini's free tier allows access to their models with limits suitable for personal use.

#### How to get a free API Key
1. Log in to Google AI Studio with your Google account: [Google AI Studio](https://aistudio.google.com)
2. Click "Get API Key" on the top left corner.

![image](https://github.com/user-attachments/assets/c238248b-2310-4f34-b94b-35d14ce39b38)
#### How to use a Gemini API Key in Newelle
1. Open Newelle settings.
2. **Important:** Click the download button to install the additional modules required for using Gemini (the download is very small).
3. Choose "Google Gemini API" as the provider.
4. Paste your Gemini API key into the "API Key" field.
5. Select the desired model.

![image](https://github.com/user-attachments/assets/953d2c04-4693-4f34-a91a-2d70e7acec5b)
#### Models and limits
You can see the limits for each model [here](https://ai.google.dev/pricing). You can check the available regions for the free tier [here](https://ai.google.dev/gemini-api/docs/available-regions).

## Open AI API
Using the Open AI APIs you can not only use [OpenAI API](https://openai.com/index/openai-api/), but also any service or program that supports OpenAI-compatible API.

**Note:** When using inference APIs, be sure that something is set in the API Key setting, otherwise it will give you "Connection error"
Some example of programs/services that support OpenAI compatible APIs:
- [g4f](https://github.com/techwithanirudh/g4f?tab=readme-ov-file#interference-openai-proxy-api-use-with-openai-python-package)
- [llama.cpp](https://github.com/ggerganov/llama.cpp/blob/master/examples/server/README.md)
- [OpenRouter](https://openrouter.ai/docs/quick-start)

#### How to use Open AI API in Newelle
To use an OpenAI-compatible service, choose "OpenAI API" as the provider, enter the API key, set the service's base URL in "API Endpoint", and choose its model. For the built-in Groq provider, use the Groq instructions above.

![image](https://github.com/user-attachments/assets/681dbdca-265a-4ddc-834b-ce5224a726b2)

From here you can also adjust multiple settings, for example:
- API Endpoint: this must be modified if you want to use and interference API. For example, if you want to use OpenRouter you can put `https://openrouter.ai/api/v1/`. By default OpenAI endpoint is set
- OpenAI Model: you can choose any model to put in the model parameter of the API
## Custom commands
Newelle allows you to use a custom command run on your system to get the output message. The output of the command will be shown as a response.

![image](https://github.com/user-attachments/assets/ba310747-9fb6-4403-875c-5d50b578d7d5)

This is an example that just gives you the list of prompts as a response.

# Local Models
Currently there are two ways to use local models in Newelle.
## "Local Model" (llamacpp)
Newelle provides a simple way to download and use local models without any other setup. (By default they run on CPU)

<img width="625" height="585" alt="image" src="https://github.com/user-attachments/assets/6e2cec6d-dc28-4108-989d-f4f829316f90" />

In case you want to install llamacpp with GPU acceleration, click on the "install" button, select your hardware and follow the setup wizard.
You can either choose to install a prebuilt binary of Llama.cpp or compile it on your machine.
Newelle already offers optimized cmake flags by default, but you can also add your own.

<img width="556" height="596" alt="image" src="https://github.com/user-attachments/assets/c2bd2aae-bd01-4b6f-9d24-697112c68272" />

Clicking on model library, you can easily explore and download new models.
<img width="682" height="649" alt="image" src="https://github.com/user-attachments/assets/522d0139-f01a-43cf-9e8c-decbbf4c4d04" />

You can also put your own models in GGUF format in the custom models folder.

## Ollama
In Newelle you can use your own Ollama instance.
### How to setup an Ollama instance
1. Download Ollama, the instructions are [here](https://ollama.com/download). Note that many distros already package it in their repos.
2. Install a model, you can find the list of models [here](https://ollama.com/library). For example, to install qwen3 8b:
    ```bash
    ollama pull qwen3:8b
    ```
3. Start the Ollama instance:
   ```bash
   ollama serve
   ```
### Use Ollama instance in Newelle
You can easily use the ollama instance by selecting it in Newelle settings.

![image](https://github.com/user-attachments/assets/0a5bc271-0c60-49f1-a347-362a3e68222c)

You can specify the model you want to use, and the endpoint of the instance. (If you followed the tutorial above, leave the default option)
