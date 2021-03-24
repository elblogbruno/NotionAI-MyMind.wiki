Since version [2.0.2](https://github.com/elblogbruno/NotionAI-MyMind/releases/tag/2.0.2) exists collections!
They allow you to have different collections or notion databases, so you can have your content in different ones.

## Video tutorial

[![Installation Tutorial](https://img.youtube.com/vi/sRn6Pk1PnSY/0.jpg)](https://www.youtube.com/watch?v=sRn6Pk1PnSY)

## How I should create the page on Notion.

### Step 1. Create Notion Structure page.
You should go and create a structured website like this one or you can duplicate it as a [Notion Template](https://www.notion.so/glassear/My-Mind-Demo-Structure-ebd913d0cfa14889b122d391a883db94):

This notion Page  |  Translates to this!
:---: | :---:
![](https://github.com/elblogbruno/NotionAI-MyMind/blob/master/doc/collections-example-notion-page.png)  |  ![](https://github.com/elblogbruno/NotionAI-MyMind/blob/master/doc/collections-example.png)

Every collection you put in here will be translated into an available collection.

Every time you add a new collection, you need to refresh on the extension, so it nows available collections. If you only have one collection it will be chosen as the default one, so you don't have to click it.

![Notion Screen](https://github.com/elblogbruno/NotionAI-MyMind/blob/master/doc/refresh-collections-menu.png)

If you already have collections created, move them into this structure page you just created.

### Step 2. Create collections

You can see a collection template [here](https://www.notion.so/glassear/985b135b6a354cf29422b28eb815b383?v=9cc3f51d804a4358b702c9e4d725d43e).

It must have these properties:
*    AITagsText (Text)
*    mind_extension (Text)
*    Tags (Multi-select Property)
*    URL (Url property)

You can change the name of the first three, but you should tell it to the server on the settings.
![Modify example](https://github.com/elblogbruno/NotionAI-MyMind/blob/master/doc/customize_properties_name.png)

You can add more properties if you want, but the selected ones must exist. When you add content, it tracks if it was added from your phone or desktop that is why there is a property called "mind_extension". You can use this to filter by elements added from phone or desktop on your collections.

![Notion Screen](https://github.com/elblogbruno/NotionAI-MyMind/blob/master/doc/notion-database-howto.jpg)