### Introduction
I really enjoy the use of Twitter as a way to learn about new ideas. People use it in all sorts of way though: sharing moods, broadcasting about their organization (old-style if you ask me), conversing or sharing links and thoughts. Once you join, you seek out some people to follow. Twitter, unlike Facebook or LinkedIn is a directed network. You can follow someone without having them follow you in return. You graph is relatively easy to obtain thanks to Twitter's API.

I still like to follow my Twitter timeline (collection of my friends' statuses) "manually" i.e. browsing through it on my phone. Once you start following a significant number of friends, this task becomes more difficult. Furthermore, if you don't choose your [Twitter] friends wisely, you end up in what has been called an _Echo Chamber_. You keep reading about the same stuff over and over. Not good for serendipitous discovery... 

How can social network analysis help identifying that echo effect? What other indicators can be extracted from Twitter to help assess the quality of a graph? Let's use Twecoll and my recent leanings from the [Coursera SNA course](https://www.coursera.org/course/sna).

### Obtaining Data
Twecoll is a Twitter data collection tool initially created to backup my tweets and favorites. It has a command-line interface as I usually 'grep' through these backup files for keywords. It has been significantly extended for the purpose of my SNA class to generate a [Gephi](https://gephi.org/) and [igraph](http://igraph.sourceforge.net/) compatible network file. The common format selected is [GML](http://www.fim.uni-passau.de/fileadmin/files/lehrstuhl/brandenburg/projekte/gml/gml-technical-report.pdf). Below is a simple example using my friend's [@oazanon](http://twitter.com/oazanon) graph. He's relatively new (read: inactive) on Twitter and the is quick to obtain. The tool collects graph data in two steps. First, it retrieves the handle's friends using the **init** command. The second step 

`$ twecoll init oazanon`

`$ twecoll fetch oazanon`

`$ twecoll edgelist -l circle oazanon`



As Oscar's network is still in early stages of development, I turned to my own network for a more substantial interpretation.

### Data Analysis
My network is depicted below as a result of running *edgelist* on my own handle.

`$ twecoll edgelist jdevoo`


The picture above shows all my friends on Twitter, i.e. people I follow. Each node is represented as a triangle. It points up if that particular friend has more followers than friends, otherwise the triangle points down. Black triangles represent nodes skipped by Twecoll. This can occur if they have more than the (configurable) 5000 friends or if they chose to keep their account private.

Edges between friends are directed and their width is proportional to the average number of tweets per day since that particular friend joined Twitter.

Finally, Twecoll uses igraph to apply a community detection algorithm and colors the friends accordingly. The edges are colored according to the membership of the target friend.

### Interpretation