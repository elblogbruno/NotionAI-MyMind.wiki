# Common issues

## Error during accessing server. Make sure the ip/port are corrects, and the server is running.

I feel like the message says it all! Please make sure server is running and you have installed it.

Are you lost installing the server?

Take a look at this video:

https://github.com/elblogbruno/NotionAI-MyMind/wiki/Installing-the-Notion-AI-My-Mind-Server#installation-video-tutorial

## No Notion credentials where provided. Please add them on the server.

You need to go into the server url and add your notion credentials. Don't know how to get the credentials? You can look here: 

https://github.com/elblogbruno/NotionAI-MyMind/wiki/Getting-the-credentials

## Too much requests to Notion API

Since 07/03/2021 Notion API changed and so put a bit more limits. This project depends on [notion-py](https://github.com/jamalex/notion-py) and so I will see if he releases a unofficial fix to this. If you see this error, maybe keep calm for 1 minute or more and try again.

## Invalid url or text was provided.

You were trying to add an url that is not a correct one. 