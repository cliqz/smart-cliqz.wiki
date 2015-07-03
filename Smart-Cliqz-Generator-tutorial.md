This page will show you how to use the [Cliqz](https://cliqz.com/) "Smart Cliqz Generator" and how to submit your changes for reviewal. We assume you already have a [GitHub account](https://github.com/join) and have installed  [git](http://git-scm.com/downloads) on your machine. We will use the commandline interface of Git in this tutorial, but you can also use applications with user interfaces such as [SourceTree](https://www.sourcetreeapp.com/)

## What is a Smart Cliqz?

A Smart Cliqz is a content-rich snippet that either displays instant information as you type or provides users with fast ways to navigate within a website before even landing there by providing the most frequent deeplinks. 

There are several types of Smart Cliqz. For example:

- Generic
![](https://github.com/cliqz/smart-cliqz/blob/master/img/generic.png)
- Currency Conversion
![](https://github.com/cliqz/smart-cliqz/blob/master/img/currency.png)
- Weather
![](https://github.com/cliqz/smart-cliqz/blob/master/img/weather.png)
- News
![](https://github.com/cliqz/smart-cliqz/blob/master/img/news.png)
- Video
![](https://github.com/cliqz/smart-cliqz/blob/master/img/video.png)


## How can I create a Smart Cliqz?

For the moment we provide only an interface to generate Generic Smart Cliqz snippets (which are the most simple type), but we plan to open-source more types in the future. 

### Step 1: [Fork](https://help.github.com/articles/fork-a-repo/#fork-an-example-repository) this repository into your account using the GitHub interface.

### Step 2: Clone your copy of this repository into your machine from a terminal (command line)

- Using https (You will be asked for your username and password)
`git clone https://github.com/<your-username>/smart-cliqz.git`
- Using ssh (You will need [ssh keys](https://help.github.com/articles/generating-ssh-keys/)
`git clone git@github.com:cliqz/smart-cliqz.git`

### Step 3: Upload this file into your Smart Cliqz Generator interface
- Click on the "Browse" button
- Navigate to the folder where you cloned this repository
- Chose the file 'data/EntityGeneric/mapping.json'

### Step 4: The fun part :)
You should see a list of all Generic Smart Cliqz loaded into the table on the left. You can search through them. If you want to edit one, click on the 
