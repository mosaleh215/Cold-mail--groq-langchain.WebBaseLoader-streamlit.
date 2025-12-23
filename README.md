# Cold Mail Generator
Tool helps a company automatically write smart, personalized cold emails to other companies that are hiring, to offer their services instead.
Saves time

**Normally:**
-A person searches job pages
-Reads job descriptions
-Writes emails manually

**With this tool:**
-You paste a company’s careers page URL
-The tool does everything automatically
⏱️ Hours of work → seconds

![img.png](imgs/img.png)

## Architecture Diagram
![img.png](imgs/architecture.png)

## Set-up
1. To get started we first need to get an API_KEY from here: https://console.groq.com/keys. Inside `app/.env` update the value of `GROQ_API_KEY` with the API_KEY you created. 


2. To get started, first install the dependencies using:
    ```commandline
     pip install -r requirements.txt
    ```
   
3. Run the streamlit app:
   ```commandline
   streamlit run app/main.py
   ```
