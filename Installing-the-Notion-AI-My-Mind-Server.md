### Linux
To install the python server, fire up your linux distributed machine and run this command.

```
wget https://raw.githubusercontent.com/elblogbruno/NotionAI-MyMind/master/setup.sh && sudo sh setup.sh
```
That's it.

The installation script will:
- Download the repo and install the server, then follow [the post installation steps down here](https://github.com/elblogbruno/NotionAI-MyMind#post-installing-steps) :


### Windows

If you are on windows, you can go to the release tab and download [the exe installer](https://github.com/elblogbruno/NotionAI-MyMind/releases) 
which will install it as easy as a normal windows program, so you don't have to bother, and install it like a normal program.

The installation setup program will:
- Extract and install the server on your computer, then follow [the post installation steps down here](https://github.com/elblogbruno/NotionAI-MyMind#post-installing-steps) :


### Manual installation

Instead, you can follow the steps down here:

- Step 1. Simply clone this repo.
```
git clone https://github.com/elblogbruno/NotionAI-MyMind
```
- Step 2. Install requirements for python server.
```
cd NotionAI-MyMind && pip -r install requirements.txt
```
- Step 3. Run the server.
```
python server.py \\Python 3.5 to versions 3.8 supported.
```

## Post-installing steps

- Step 1. Create Notion Database.
It must have this properties selected and add more properties if you want, but the selected ones must exist. (AITagsText (text) and URL (url property)) 
![Notion Screen](https://github.com/elblogbruno/NotionAI-MyMind/blob/master/doc/notion-database-howto.jpg)

- Step 2. Go to your servers IP and fill the data needed (Token, Notion Database URL and clarifai api key) (The url will be opened automatically if you don't know what url it is).

![Options Screen](https://github.com/elblogbruno/NotionAI-MyMind/blob/master/doc/options_python.png)

- Step 3. Load the extension on your chromium Browser or download from chrome or firefox [store](#extensions)

![Extension Screen](https://github.com/elblogbruno/NotionAI-MyMind/blob/master/doc/extension_howto.png)

- Step 4. Change the config of your extension to your local server IP.
![Settings Screen](https://github.com/elblogbruno/NotionAI-MyMind/blob/master/doc/settings_howto.png)

- Step 5. ENJOY!
