# Doing the Do

Running the scraper is the main purpose of Baleen. 

Before you run Baleen however you will need to make sure you have the following configuration files loaded into the app.

1. A Scrape Config
2. A Page Config
3. A Setting Config (this is created by Baleen on your first launch and automatically added into the app, however if you want to create different settings configs you can

> Action Configs are not required for Baleen to run

## Making your own config files

While the extensions main purpose is to generate these files for you, sometimes it can be helpful to make these files yourself or at least know how to edit them. I would not recommend trying to make your own action, or scrape config as the extension handles a lot of the grunt work. However knowing the setup can allow you to make on the fly adjustments to your scraping process.

There are four types of configs:
1. `scrape_config`,
2. `action_config`,
3. `page_config`, 
4. `settings`

### Making a Page Configuration

While the "Page Crawl" feature in theory can generate these for you, the structure of them can be easily understood and used to make customized lists of pages to scrape.

```json
{
  "pages": [
      "https://somesite.net//stealer",
      "https://somesite.net/money/givemeurmoney"
  ],
  "type": "page_config"
}
```
You can put any url in the "pages" lists, however they will only be fully utilized by Baleen if the url matches one of the defined URLRules

### Editing Actions / Scrapes

<p align="center">
<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/56f8a985-9bd5-47cc-9fcb-9361bf470dc9" />
<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/434c9295-02cb-44b5-8e3a-065bf6fe013b" />
</p>

> Example generated configurations

While a lot of this probably should not be touched. A few things you can change for different configurations would be the `urlPattern`, `time` field for items in the `events` lists of each sub action, and the `name` field for the scraping elements. 

If you know regular expressions you can manipulate the `urlPattern` field for whatever works best for your operation. The default "wildcard" is just `\S+` which matches one or more non-white space character. 



