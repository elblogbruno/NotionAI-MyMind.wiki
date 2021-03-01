## Installing

### Prerequisites

Right now there is no official way of accessing the Notion API but there is a little work-around to get your credentials.
You need to have an account on [Notion.so](https://notion.so/) and need to be logged in your browser.

### Getting your credentials

On to the chrome extension settings, you can get your needed token_v2! It is necessary for the Python server. (Hidden in the photo for obvious reasons)         |  For AI Tagging you need to create a free account at [Clarifai](https://www.clarifai.com/) and create an Application named whatever you want and get the API key.(*)
:-------------------------:|:-------------------------:
![](https://github.com/elblogbruno/NotionAI-MyMind/blob/master/doc/getting_cookie.png)  |  ![](https://github.com/elblogbruno/NotionAI-MyMind/blob/master/doc/clarifai.png)

TokenV2 is updated automatically when it changes (it occurs when you log out of notion or it expires), so Notion AI My Mind should always work. ☻ You can also change it manually of course.

*If you enter a clarifai api key, clarifai will be used. (Clarifai is cloud base, non gpu dependant, image is tagged on clarifai's servers) if you leave it blank it will use local tensorflow (will use cores of your server but image will be processed locally)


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

### I have installed the server, what to do next?

After installing the server, you can follow the post-installation steps here:

https://github.com/elblogbruno/NotionAI-MyMind/wiki/Post-server-installation-steps.

These steps cover creating the notion database and entering the credentials.
