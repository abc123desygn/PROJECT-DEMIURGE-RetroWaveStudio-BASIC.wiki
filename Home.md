# Welcome to the PROJECT-DEMIURGE-RetroWaveStudio-BASIC wiki!

![PROJECT DEMIURGE LOGO (MAGNETRON)](https://github.com/abc123desygn/PROJECT-DEMIURGE-RetroWaveStudio-BASIC/assets/121518935/5b79437c-dab4-4026-bf3e-7f843ebbf463)
 


The **BASIC** versions of **ProjectDemiurge** SOFTWARE are the simplest versions (of each **SOFTWARE**) available. 

## **STEPS:**
1. RUN CELL 1
<img width="1250" alt="Screenshot 2023-09-01 at 12 36 45 PM" src="https://github.com/abc123desygn/PROJECT-DEMIURGE-RetroWaveStudio-BASIC/assets/121518935/58b05d17-a89f-4bcc-87ae-9db7d7d429e9">

2. RUN CELL 2
3. RUN CELL 3 (MOUNT YOUR GOOGLE DRIVE. YOU MUST HAVE A GOOGLE ACCOUNT)
4. RUN THIS CELL
5. **UPLOAD UP TO 16 IMAGES OF YOUR SUBJECT** (CROP IMAGES TO 512 X 512 HERE: https://www.birme.net )
6. **START TRAINING** **THE ARTIFICIAL INTELLIGENCE ON THE**
 PHOTOS OF YOUR SUBJECT.
<img width="1250" alt="Screenshot 2023-09-01 at 12 37 02 PM" src="https://github.com/abc123desygn/PROJECT-DEMIURGE-RetroWaveStudio-BASIC/assets/121518935/d1aef1fa-4fbe-4efa-9e29-52b9caebcc1d">

7. RUN CELL 7
8. **GENERATE PREVIEW IMAGES**
9. RUN CELL 9
10. RUN CELL 10
11. RUN CELL 11
12. **GENERATE YOUR IMAGES** (BE SURE TO USE THE TOKEN PHRASE). IMAGES CAN BE GENERATED IN CELL 12A OR 12B. CELL 12B HAS A USER INTERFACE WHILE CELL 12A DOES NOT.

<img width="1250" alt="Screenshot 2023-09-01 at 12 37 19 PM" src="https://github.com/abc123desygn/PROJECT-DEMIURGE-RetroWaveStudio-BASIC/assets/121518935/dda7fa8d-2934-4089-afaa-834463019557">


# FAQ

### What is ProjectDemiurge?

ProjectDemiurge is a research project from **THE ABC 123 GROUP** on **MAGNETRON TECHNOLOGY (REALITY MATRIX).**

### GOOGLE COLAB
The document you will be using is not a static web page, but an interactive environment called a Colab notebook that lets you write and execute code.

The requirements to run this SOFTWARE are quite high so we will be using Colaboratory. Colab notebooks execute code on Google's high end cloud servers, meaning you can leverage the power of Google hardware, including GPUs and TPUs, regardless of the power of your machine. All you need is a browser. You can also use this notebook to set up ProjectDemiurge SOFTWARE locally instead of on the cloud. Colab runtimes are also ephemeral (meaning everything you installed/put on the system gets erased each and every time you disconnect and delete a session), but your data will be saved to your Google drive. The free tier of Google Colab requires no subscription and gives you a fair amount of free compute units that renew. If you need more compute units or access to faster more powerful machines you can purchase a subscription for the PRO or PRO+ version of Google Colab [HERE](https://colab.research.google.com/signup). You can also purchase compute units as needed without a subscription (prepaid). To use Google Colab first sign up for a free Google Gmail account (you also get a free Google Drive to store your files) [HERE](https://accounts.google.com/signup). 

Google Colab runs on a pre-configured **Linux** Ubuntu system with **Python** Pre-Installed.




*  ### **PROMPT** = What you want to see in the generated images (separate with commas)
*  ### **NEGATIVE** **PROMPT** = What you don't want to see in the generated images (separate with commas)


*  ### 👨‍🎤 **ukj person** = **subject in your photos** (use the term **"ukj person"** as the name of your **subject**) 🖼️

e.g **PROMPT** - photo of **ukj person** in a suit.

(This will generate images of the **subject** in a suit)

* ### num_samples: number of images to generate from your text prompt

* ### guidance_scale: this is a parameter to control how much the model should respect your prompt.

**GUIDANCE SCALE VALUES**

1 – Mostly ignore your prompt.

3 – Be more creative.

7 – A good balance between following the prompt and freedom.

15 – Adhere more to the prompt.

30 – Strictly follow the prompt.

* ### INFERENCE STEPS

The ARTIFICIAL INTELLIGENCE in ProjectDemiurge starts with an image that consists of random noise. Then it continously denoises this image over and over again to steer it to the direction of your prompt. Inference steps controls how many steps will be taken during this process.


* ### WIDTH AND HEIGHT

Width and height: The size of the output image. You should set at least one side to 512 pixels for v1 models. For example, set the width to 512 and the height to 768 for a portrait image with a 2:3 aspect ratio. Set at least one side to 768 when using the v2-768px model.

### Can you train the A.I to recognize and generate images of specific objects or animals instead of just people?
YES! This makes ProjectDemiurge ideal for advertising.

### What if I run out of space on my Google Drive?
If you run out of space on your Google Drive here are your options:

1) Use another Google Drive
2) Delete unwanted sessions (Step 12). You will no longer be able to generate images from the trained model from that training session. Sessions take up about 2 GB of storage on your Google Drive.
3) Delete ControlNet extensions folder. ControlNet is installed on your Google Drive but can be (re)installed and updated when you run the notebook again. "**MyDrive > sd > stable-diffusion-webui > extensions**" on your Google Drive in the folder "**sd-webui-controlnet**". Installing all ControlNet modules takes up about 5 GB on your Google Drive (out of 15 GB on the free subscription plan).
4. Purchase more storage space for your Google Drive [HERE](https://one.google.com/storage?i=m&utm_source=drive&utm_medium=web&utm_campaign=g1_widget_normal#upgrade).

### What is underfitting? 🤖
Underfitting occurs when a model is not able to make accurate predictions based on training data and hence, doesn’t have the capacity to generalize well on new data. Another case of underfitting is when a model is not able to learn enough from training data, making it difficult to capture the dominating trend (the model is unable to create a mapping between the input and the target variable).
Machine learning models with underfitting tend to have poor performance both in training and testing sets (like the child who learned only addition and was not able to solve problems related to other basic arithmetic operations both from his math problem book and during the math exam).


### What is overfitting? 🤖
A model is considered overfitting when it does extremely well on training data but fails to perform on the same level on the validation data (like the child who memorized every math problem in the problem book and would struggle when facing problems from anywhere else). An overfitting model fails to generalize well, as it learns the noise and patterns of the training data to the point where it negatively impacts the performance of the model on new data. If the model is overfitting, even a slight change in the output data will cause the model to change significantly. Models that are overfitting usually have low bias and high variance.


### What is a .ckpt file?
The .ckpt file extension is commonly used for checkpoint files, and the file is also referred to as the weights of the [model](https://bytexd.com/what-is-a-machine-learning-model/) as it contains the weights and biases of the model. Although not exactly accurate, we can think of it as the model file. Checkpoint files are used to save the state of a program or process at a particular point in time.

When it’s done, you should find your model in your Google Drive.