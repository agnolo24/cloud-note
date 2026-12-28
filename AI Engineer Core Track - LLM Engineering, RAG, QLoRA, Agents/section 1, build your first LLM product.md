
# 1. Day 1 - Running Your First LLM Locally with Ollama and Open Source Models

- `Git hub repo of this course:` https://github.com/ed-donner/llm_engineering
-  Installing Ollama 
	- To open it launch a terminal and type `olama`
	- now we need to install a llm: `gemma3:270m `, the '270m' is it's parameter size(m is million)
	- command to install the model in ollama is: `ollama run modelName`, in this case it's `ollama run gemma3:270m`
	- since it is a very small model it is dumb!!
	- to stop the conversation we need to click `ctrl + d`
	- in the course the author is installing a larger model but due to the systems limitation we can't follow it, it's just an experiment with the same process we just did with the gemma3:270m


# 2. Day 1 - Spanish Tutor Demo with Open-Source Models & Course Overview

- Installing and running `gpt-oss`, a higher model of Open-AI


# 3. Your Path to Becoming a Proficient AI Engineer

- Just rode map of other course
- ![[Pasted image 20261225202925.png]]


# 4. Day 1 - Setting Up Your LLM Development Environment with Cursor and UV

![[Pasted image 20261227215438.png]]


# 5. Day 1 - Setting Up Your PC Development Environment with Git and Cursor

This contain the guide to setup the set-up instructions for the windows


# 6. Day 1 - Mac Setup: Installing Git, Cloning the Repo, and Cursor IDE

This contain the guide to setup the set-up instructions for the Mac and Linux.
It contain:
- set-up git
- cloning the repo: https://github.com/ed-donner/llm_engineering
- installing cursor



# 7. Day 1 - Installing UV and Setting Up Your Cursor Development Environment

- walking around the cursor IDE
- installing UV
- documentation of uv is available in: https://docs.astral.sh/uv/getting-started/installation/#standalone-installer

steps followed in this section:

1. point the current directory to the cloned repo
2. did `uv sync` (since the cloned project already init the project it will sync with the packages in the 'pyproject.toml', to know more learn the documentation of the uv..)

# 8. Day 1 - Setting Up Your OpenAI API Key and Environment Variables

- creating and open-ai and creating the API key
- adding the api key to the `.env`


# 9. Day 1 - Installing Cursor Extensions and Setting Up Your Jupyter Notebook

- installing the python extension in the cursor
- installing the jupiter extensions in cursor from the microsoft 
