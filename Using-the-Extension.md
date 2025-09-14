Now that we have the extension loaded into our browser we can start to scrape some data!

# Important Concepts

## URL Rules

A URL Rule in the context of Baleen is simply a regex pattern for a domain and its path segments. To create a new URL Rule we can either paste in a url into the `Type a URL` input box, or my personal favorite clicking the `Use Current URL` button. 

<img width="644" height="715" alt="image" src="https://github.com/user-attachments/assets/ec47f349-5bf0-4895-affe-917c9cce4d86" />

I am going to show an example on a website for different kinds of flowers: `flower-db.com`

<img width="1638" height="821" alt="image" src="https://github.com/user-attachments/assets/a9176483-8fdc-4f57-9307-d5725cd556b6" />

After pressing the `Use Current URL` button we will see that the URL has been split into path segments, with a toggle button `Use Wildcard`. This `Use Wildcard` toggle will allow us to select which part of the path segment we want to be able to match to other values.

Looking at the first url `https://www.flower-db.com/en/flowers/clematis` we can see the type of flower is the final path segment. We can quickly confirm this by looking at another similar page `https://www.flower-db.com/en/flowers/begonia-fenicis`. 

<img width="604" height="512" alt="image" src="https://github.com/user-attachments/assets/faaa7a24-e11b-4a62-9730-b7a91eb2cac9" />

We can see after toggling the `Use Wildcard` for this path segment our URL Rule looks different. There should be a \S+ for the portions that have wildcards. `\S+` to regular expressions means it will match any non whitespace characters in that location.

## Element Selection

We should see a section `Element Selections`. Clicking on it will open a small container with a toggle for `Highlight Mode`

<img width="645" height="254" alt="image" src="https://github.com/user-attachments/assets/14b904c5-8232-43c0-b531-a65c0cb113dd" />


When `Highlight Mode` is enabled you should see a dashed orange box around elements when you hover over them.

> While highlight mode is enabled Baleen will capture events that would normally change your tab (clicking a link, etc..) This is done so you can select elements easily without needing to change tabs or urls. After you are done highlighting remember to disable `Highlight Mode` so you can return to your expected browser functionality.

<img width="1637" height="844" alt="image" src="https://github.com/user-attachments/assets/68c62345-fa2d-42b8-b3e8-6157c45e8d21" />


While `Highlight Mode` is enabled we can now click on the elements that we would like to scrape. You will see an item appear in the Element Selection section that represents some of that information, as well as the items being highlighted on your screen. 

<img width="1634" height="792" alt="image" src="https://github.com/user-attachments/assets/ddaab878-7516-43b5-bbbb-86224d531be6" />

We can optionally give names to these elements using the `Name` field. This will allow easier use of the data after scraping. It is not required to scrape data, but it is highly recommended to use this feature.

<img width="585" height="509" alt="image" src="https://github.com/user-attachments/assets/4529799a-221c-4738-be25-29282649d63b" />


## Actions

Actions are user actions we can record that will be ran before the scraping takes place. It is not a perfect system but ideally you can do things like searching for elements before scraping them. While they are supported right now I think the explanation for them might be a little convoluted and confusing. For most things you will likely be able to just use the URL Rule and Element Selection stuff. If you are hard pressed to use the actions please ask me on discord or in person at dev camp. Sorry i sleepy

## Exporting Configs

After we have created our URL Rule, and Element Selections we will
