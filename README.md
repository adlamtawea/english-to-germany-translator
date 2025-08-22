# \# English → German Translator 🌍🇩🇪

# 

This project is a simple web app that translates English text into German using a pre-trained \[Hugging Face Transformers](https://huggingface.co/) model (`t5-small`).  

It provides a clean web interface where you can type English sentences and get instant German translations.



---



\## 🚀 Features

\- Translate any English text into German.  

\- Simple and intuitive web interface (text box + submit button).  

\- Packaged with Docker for easy deployment locally or in the cloud.  



---



\## 🛠️ Setup Instructions (Run Locally with Docker)



1\. \*\*Clone this repository\*\*:

&nbsp;  ```bash

&nbsp;  git clone https://github.com/your-username/english-german-translator.git

&nbsp;  cd english-german-translator



2\. Build the Docker image:



docker build -t eng-de-translator .





3\. Run the container:



docker run -p 7860:7860 eng-de-translator





4\. Open your browser and go to:



http://localhost:7860



5\. How to Use



Enter your English text in the input text box.



Click on Submit.



The app will display the German translation below the input.



Example:



Input: How are you?



Output: Wie geht es dir?



6\. Known Issues / Limitations



The model size is relatively large.



On the first run (especially in Docker or Hugging Face Spaces), the model download may take up to 1 hour.









