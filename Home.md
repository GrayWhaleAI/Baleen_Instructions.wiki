# Welcome to the Baleen wiki!

Hopefully any questions you have about Baleen can be quickly found here, if not reach out to Cal in person or on the DevCamp Discord

## What is Baleen

Baleen is a system of tools designed to reduce the barriers to entry for data collection.

Baleen consists of a Chrome Extension and a local Application (Windows/MacOs).

## Baleen Extension

The Baleen Extension provides a way for users to create pattern matching rules for the scraper, and associate `Actions` and `Scrapes` with those rules. The extension will produce `.json` configuration files that get fed directly into the application.

## Baleen Application

The Baleen Application takes in the generated configuration files and uses them to scrape information. The application will run a `Selenium` instance of Chrome to accomplish this task.

## Requirements

1. Chrome (This will be used by the Baleen Application)
2. A Chromium based browser (to load the browser extension)

If on MacOS you will need to be using the ARM based Mac systems, Intel Macs are not supported. Unfortunately this is just due to the bundling process. 

Windows should be okay if on Windows 11.

## Reporting Problems or Making Suggestions 

[Baleen Report Form](https://forms.gle/LdhLCaD8cQ59qTzW8)

Above is a google form you can use to report issues you encounter, or to make suggestions for features. 