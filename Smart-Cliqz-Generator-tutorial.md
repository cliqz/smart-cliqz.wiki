This page will show you how to use the [Cliqz](https://cliqz.com/) "Smart Cliqz Generator" and how to submit your changes for reviewal. We assume you already have a [GitHub account](https://github.com/join) and have installed  [git](http://git-scm.com/downloads) on your machine. We will use the commandline interface of Git in this tutorial, but you can also use applications with user interfaces such as [SourceTree](https://www.sourcetreeapp.com/)

## What is a Smart Cliqz?

A Smart Cliqz is a content-rich snippet that either displays instant information as you type (Direct Answer Smart Cliqz) or provides users with fast ways to navigate within a website before even landing there by providing the most frequent deeplinks (Navigational Smart Cliqz). 

Some example for Direct Answers Smart Cliqzes:

- Currency Conversion
![](https://github.com/cliqz/smart-cliqz/blob/master/img/currency.png)
- Weather
![](https://github.com/cliqz/smart-cliqz/blob/master/img/weather.png)
- News
![](https://github.com/cliqz/smart-cliqz/blob/master/img/news.png)
- Video
![](https://github.com/cliqz/smart-cliqz/blob/master/img/video.png)


Expample of a Navigational Smart CLiqz:
- amazon.de
![](https://github.com/cliqz/smart-cliqz/blob/master/img/generic.png)


## How can I create a Smart Cliqz?

For the moment we provide only an interface to generate  Navigational Smart Cliqzes (which are the most simple type), but we plan to open-source more types in the future. 

### Step 1: [Fork](https://help.github.com/articles/fork-a-repo/#fork-an-example-repository) this repository into your account using the GitHub interface.

### Step 2: Clone your copy of this repository into your machine from a terminal (command line)

- Using https (You will be asked for your username and password)

`git clone https://github.com/<your-username>/smart-cliqz.git`

- Using ssh (You will need [ssh keys](https://help.github.com/articles/generating-ssh-keys/))

`git clone git@github.com:<your-username>/smart-cliqz.git`

### Step 3: Upload this file into your Smart Cliqz Generator interface
- Click on the "Browse" button
- Navigate to the folder where you cloned this repository
- Chose the file 'data/EntityGeneric/mapping.json'

![](https://github.com/cliqz/smart-cliqz/blob/master/img/sc-empty.png)

### Step 4: The fun part :)
You should see a list of all Navigational Smart Cliqz loaded into the table on the left. You can search through them. If you want to edit one, click on the "Edit" button next to it. If you want to create a new one, click on the "New Snippet" button. Clicking on the Save button will save your changes, and as you edit the JSON file that defines a Navigational Smart Cliqz, you can see your changes in the preview box below

![](https://github.com/cliqz/smart-cliqz/blob/master/img/sc-edit.png)


#### Understanding the structure of the JSON object

Each Navigational Smart Cliqz should have the following keys:

`url`: The homepage of this domain (Users will land here if they click on the title of the result

`data`: Object that must contain the fields below

`data.name`: The title of this Smart Cliqz

`data.template`: Do not change, should always be `entity-generic`

`data.icon`: The icon that is displayed right next to the title

`data.actions`: Array of objects of type `Action` (see below)

`data.links`: Array of objects of type `Link` (see below)

#### Actions
Actions are the buttons that are listed horizontally on the left of the smart cliqz. They should represent main activities that users might want to do within that domain (e.g: Login, Go to My account, Buy tickets, etc). They should contain the fields:

`url`: The url the user is led to if they click on this action

`title`: The displayed name of the action

`color`: __deprecated__ (leave empty)


#### Links

Links are the horizontally aligned boxes. They should represent the most frequent pages within that website (e.g: Tickets, News, etc) . Each link should have the following fields:

`url`: The url the user is led to if they click on this link

`title`: The displayed name of the link

`icon`: The icon that is displayed within the link.


## Publishing your changes

Please push your changes to your own fork first

`git push origin master`

Then make a [Pull Request](https://help.github.com/articles/using-pull-requests/) using the GitHub interface.


Thank you for using [Cliqz](https://cliqz.com) :). 

P.S: We crave every form of feedback. If you have a problem (related or not to the smart cliqz), or if there is one feature that you particularly like and would like us to work more on, [please let us know](https://cliqz.com/support). We'd love to hear what you think and we need your help to make internet navigation a more enjoyable experience than ever.