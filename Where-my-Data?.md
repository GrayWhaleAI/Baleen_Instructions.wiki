# Baleen Data

On MacOS Baleen will store its scrape data to `Documents/Baleen/scrapes/scrape-data-<big-friggen-number>.json`

On Windows Baleen will store its scrape data to the `scrapes` folder located in the same directory as the application.

## Data Format

<p align="center">
<img width="1044" height="531" alt="image" src="https://github.com/user-attachments/assets/24e6cf95-95eb-48df-8eda-ba65c809cc79" />
</p>

Baleen saves its scraping data in JSON format. Where the main key for each datapoint will be the url the data was collected from.

Inside the value for each of these keys we have an array (this is an outdated feature and will be removed soon, from legacy baleen content)

Inside of that array however is another dictionary object where we can access two fields `data` and `time` (`time` is more for internal usage, like comparing to newer data etc..). 

The `data` field will contain a list of objects/dictionaries with fields `name` and `value`. The name is the user defined name for the element, and the `value` is the result of the scraping operation.

