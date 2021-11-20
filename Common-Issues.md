# Common issues

## Error during accessing server. Make sure the IP and port are correct, and the server is running.

I feel like the message says it all! Please make sure the server is running and you have installed it.

Are you lost installing the server?

Take a look at this video:

https://github.com/elblogbruno/NotionAI-MyMind/wiki/Installing-the-Notion-AI-My-Mind-Server#installation-video-tutorial

## No Notion credentials were provided. Please add them to the server.

You need to go into the server URL and add your notion credentials. Don't know how to get the credentials? You can look here: 

https://github.com/elblogbruno/NotionAI-MyMind/wiki/Getting-the-credentials

## Token was invalid or expired

If you once log out of your Notion account or after a long period of time, the Token V2 you entered can expire. Please login again or go to the extension settings and check which is the new Token V2 and enter it on the server settings.

PD: the software should do it automatically, but sometimes things don't work as we want to 😅

## Too many requests to Notion API

Since 07/03/2021 Notion API changed and so put a bit more limits. This project depends on [notion-py](https://github.com/jamalex/notion-py) and so I will see if he releases an unofficial fix to this. If you see this error, maybe keep calm for 1 minute or more and try again.

## Invalid URL or text was provided.

You were trying to add an URL that is not the correct one. 