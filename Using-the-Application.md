# Baleen App

<p align="center">
<img width="1590" height="820" alt="image" src="https://github.com/user-attachments/assets/afee55e2-4d3a-4afd-ba3b-7e06aff1b225" />
</p>

This amazing UI/UX experience is the Baleen Application.

## Main Features 

<p align="center">
<img width="708" height="186" alt="image" src="https://github.com/user-attachments/assets/269c6c81-2825-46da-be54-960fdbbc44ad" />
</p>

The bulk of important actions available to you are placed in the menu bar at the top of the window.

### Configs

The `Configs` option allows us to load in Baleen configuration files produced by the extension.

<p align="center">
<img width="416" height="132" alt="image" src="https://github.com/user-attachments/assets/24f7b27c-a504-49a9-b8ec-19e7695ad761" />
</p>

There are three options:
1. Load Config Folder
2. Load Config File
3. Load Page List (.csv, .tsv, .xlsx, .json)

#### Load Config Folder
Using this option will open a file explorer window in the Baleen App

<p align="center">
<img width="763" height="396" alt="image" src="https://github.com/user-attachments/assets/565c4a91-c575-458a-aa40-1f131afec3a4" />

</p>

When using this feature ensure the selected directory only contains Baleen generated configs, or your scraping instance may not be able to start correctly.

<p align="center">
<img width="476" height="186" alt="image" src="https://github.com/user-attachments/assets/8a7928ec-4aa7-4abf-8d68-6105e0e46836" />
</p>

#### Load Config File
This option will also open a file explorer, however you will only be able to select one file at a time. This can be useful if you have your config files placed in random places. 

Baleen's file browser will highlight .json files in green to make the finding process a little bit easier.

#### Load Page List (.csv, .tsv, .xlsx, .json)

This is a bit of an experimental feature. It will open a file explorer much like the other two options, however this file does not need to be a Baleen Config file. Your file of choice will need to contain a column called "pages" that Baleen will use to generate a configuration file. 

> If using a JSON you will need it to be in a "record" format.

```json
[
  {
    "name": "yadayada",
    "pages": "https://www.somewebsite.com/idk/something"
  },
]
```

### Settings

There are currently not a ton of settings to customize.

<p align="center">
<img width="797" height="335" alt="image" src="https://github.com/user-attachments/assets/68d4c336-f7f9-4f9a-8b11-92818b69b6de" />
</p>

> There are no UI Settings yet, no idea why I even made that.

1. Minimum Sleep(s): The minimum time in seconds to wait before Baleen will move to the next page
2. Maximum Delay(s): The maximum delay Baleen will additionally apply to the sleep time
3. Headless Mode: If enabled a browser window will not open and Baleen will operate in the background.

> Disabling Headless Mode can make debugging the scraping process a little easier, but having it disabled can improve your machines performance as the GPU is not being taxed as much.

### Run

<p align="center">
<img width="404" height="153" alt="image" src="https://github.com/user-attachments/assets/529fc0d9-329c-4d5b-bff2-bfaacea4d959" />
</p>

We have three options for running Baleen processes

1. Run Sample: Run a smaller subset of scrapes to test our data output
2. Run All: Run the entire scrape, on all pages
3. Page Crawl: A way to generate a list of pages for Baleen to scrape

I'm going to talk about Page Crawling, and save the Running for a separate page so I can dive in a little deeper.

#### Page Crawl
The Page Crawl feature can utilize the generated URLRules, and a starting page to try and generate a list of pages for you to use.

<p align="center">
<img width="799" height="396" alt="image" src="https://github.com/user-attachments/assets/9132f87e-ae75-496f-ab7d-1a1333b10353" />
</p>

This feature is fairly new and has it's share of problems(Baleen wide epidemic atp)

However when it works it can be a really easy way to generate a bunch of pages for Baleen to utilize.

**Important Settings**

The Minimum Page Count will set the minimum amount of pages Baleen will need to find before exiting. However Baleen will also exit this process once it runs out of pages to visit. Sometimes if Baleen is struggling to find similar pages that meet the rule requirements setting this to a lower number can result in less time wasted.

The Time Delay feature is essentially the same as the one in the Settings, increasing this value can result in better generations because it gives the browser more time to load elements, which may contain links to pages that match the URLRule.


### Help

<p align="center">
<img width="337" height="126" alt="image" src="https://github.com/user-attachments/assets/b1d97db9-0100-4053-bc9a-17c1cb6ee159" />

</p>

Honestly don't use the starter guide lol.

The "Report an Issue" option will open a google form where you can report any issues, or make feature recommendations.

It allows for uploading of JSON files so I can inspect the generated configurations and test later. You can also upload images, and other files if needed. 

Please use this feature, especially if Baleen does not do what you want it to do. 


