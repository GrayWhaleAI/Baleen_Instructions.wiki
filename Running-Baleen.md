# This is what we came here for

## Requirements to Run

Before you run Baleen you will need to make sure you have the following configuration files loaded into the app.

1. A Scrape Config
2. A Page Config
3. A Setting Config (this is created by Baleen on your first launch and automatically added into the app, however if you want to create different settings configs you can

> Action Configs are not required for Baleen to run

## Run Options
<p align="center">
<img width="325" height="153" alt="image" src="https://github.com/user-attachments/assets/153c618e-598c-4f42-a5e5-0a7513e0409a" />
</p>

Check out the ["Using the Application"](https://github.com/GrayWhaleAI/Baleen_Instructions/wiki/Using-the-Application) section for more detailed information on Page Crawling. This page will only talk about "Run Sample" and "Run All"

## Run Sample 

The Run Sample feature will generate a minimum subset of pages to run the Baleen scraper on. This can be useful for quick debugging of your configurations on real webpages. The underlying mechanic is the same as the "Run All" feature so anything mentioned in that section can apply here.

### Potential Issues
Some webpage url's will have a different url once your browser actually visits the page vs when it is stored in a page config. 

**Example**
The following page "https://www.thriftbooks.com/w/bridge-to-terabithia-by-katherine-paterson/252054/" when actually loaded by the browser will change the url to "https://www.thriftbooks.com/w/bridge-to-terabithia-by-katherine-paterson/252054/#edition=2414517&idiq=11917891" or something of this nature. 

Unfortunately at the moment Baleen does not have the tools to deal with this change, and the pattern matching for the URL Rule during the "Run Sample" operation can fail to process. (Working on a fix)


## Run All

<p align="center">
<img width="810" height="396" alt="image" src="https://github.com/user-attachments/assets/e9710d46-8a5b-4f34-8a32-f514b2c8d543" />
</p>

After selecting either of the Run options you will be presented with a window in the app. This window will contain information about the progress and status of your scrape.

Baleen will track how long it spends per iteration and average that value as it continues to scrape. It will multiply this value by the remaining page count to determine a rough estimation for when the process will finish. 

If you need to stop the scrape at any time click the "Stop" button. This will trigger a stop event, which may require Baleen to finish it's current iteration to accomplish. (It may not stop right away but should stop shortly after pressed)



