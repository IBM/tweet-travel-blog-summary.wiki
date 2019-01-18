Welcome to the tweet-news-summary wiki!
# Umbrella SI Journey

Knowledge Base: Leverage IBM Cloud, Watson services, Data Science Experience and Open source technologies to derive insights from unstructured text content generated in various business domains.

# Short Name

 Build a knowledge graph from documents.

# Short Description

One of the biggest challenge in the industry today is, how to make the machines understand the data in the documents just like a human can understand the context and intent of the document by reading it. The first step towards it is to somehow convert the unstructured information (free-floating text and tables text)  to somewhat structured format and then process it further. That’s where Graphs play a major role in giving shape and structure to the unstructured information present in the documents. In this Code pattern, we address the problem of extracting knowledge out of **text and tables** in **domain-specific** word documents. A **domain-specific** knowledge graph is built on the knowledge extracted making the knowledge queryable. This Code Pattern is intended to help Developers, Data Scientists to give structure to the unstructured data. This can be used to shape their analysis significantly and use the data for further processing to get better Insights. 


# Offering Type

Cognitive

# Introduction

In any business, word documents are a common occurrence. They contain information in the form of raw text, tables, and images. All of them contain important facts. In this Code pattern, we address the problem of extracting knowledge out of **text and tables** in **domain-specific** word documents. A knowledge graph is built on the knowledge extracted making the knowledge queryable. The best of both worlds - training and rules-based approach is used to extract knowledge out of documents.


What makes this Code Pattern valuable:
* The ability to process the tables in .docx files along with the free-floating text. 
* And also the strategy on combining the results of the real-time analysis by Watson NLU and the results from the rules defined by a Subject matter expert or Domain expert.
 
# Author

By [Neha Setia](https://www.linkedin.com/in/nehasetia),  [Vishal Chahal](https://developer.ibm.com/code/advocates/vishal-chahal), [Manjula Hosurmath](https://developer.ibm.com/code/advocates/manjula-hosurmath)

# Code

* https://github.com/IBM/tweet-news-summary/

# Demo

N/A

# Video


# Overview

In this Code pattern, we address the problem of extracting knowledge out of text and tables in word documents. A knowledge graph is built on the knowledge extracted making the knowledge queryable.

This pattern demonstrates a methodology to derive insights from the document containing raw text, information in tables with IBM Cloud, Watson services, Python package Mammoth, Python NLTK and IBM Data Science experience. The best of both worlds - training and rules-based approach are used to extract knowledge out of documents.

# Flow

![](https://github.com/Neha-Setia/summarizingTheArticleAndTweetingIt/blob/master/doc/source/images/architecture.png)

1.  User logs into Watson Studio create an instance which includes object storage.
2.  User uploads the data file to the object storage.
3.  User imports a Jupyter Notebook from the URL.
4.  User runs the processing techniques & creates a statistical model for topics in the notebook.
5.  User explores the visualization in the notebook and can export the output to object storage.


## Included components

* [IBM Watson Studio](https://www.ibm.com/cloud/watson-studio): Analyze data using RStudio, Jupyter, and Python in a configured, collaborative environment that includes IBM value-adds, such as managed Spark.

* [IBM Cloud Object Storage](https://console.bluemix.net/catalog/services/cloud-object-storage): An IBM Cloud service that provides an unstructured cloud data store to build and deliver cost effective apps and services with high reliability and fast speed to market. This code pattern uses Cloud Object Storage.

* [Jupyter Notebooks](http://jupyter.org/): An open-source web application that allows you to create and share documents that contain live code, equations, visualizations and explanatory text.

## Featured technologies

* [Data Science](https://developer.ibm.com/code/technologies/data-science/): Systems and scientific methods to analyze structured and unstructured data in order to extract knowledge and insights.
* [Analytics](https://developer.ibm.com/code/technologies/analytics/): Analytics delivers the value of data for the enterprise.
* [Python](https://www.python.org/): Python is a programming language that lets you work more quickly and integrate your systems more effectively.

# Blog

Title -  Unlock new opportunities to grow your business through twitter.

Twitter’s Value for Marketing is not hidden from all of us. Twitter is like the “Swiss Army knife” of social media. Like the classic penknife, which contains a multifaceted toolset designed to serve a variety of functions, you can use Twitter for multiple purposes, depending on your business goals and needs. However, growing your Twitter account and turning it into an actual tool that generates leads and builds up your brand. Growing a real following on Twitter takes more than sending out Tweets whenever your company has a product being released or an upcoming event. It’s about engaging with your target audience and interacting with them. Hashtags are so darn important in doing so. A hashtag is a label used on social media sites that make it easier to find information with a theme or specific content. Associations can use hashtags to reach their target audience and to help members filter information.

This code pattern has been designed to give a detailed description to developers who are keen on increasing their business through social media marketing. In this Code Pattern, we ran text Summarization on the stories, converted them into a meaningful impactful tweet and tweeted it using twitter API with relevant Hashtags.

[A Brief about Text Summarization](https://machinelearningmastery.com/gentle-introduction-text-summarization)

When the reader has completed this code pattern, they will understand how to:

* Quickly summarize the text from documents & news feeds.
* Create topic modeling on the text to extract important topics.
* Create visualizations for a better understanding of the data.
* Interpret the summary and visualization of the data.
* Tweet it on Twitter.
View the entire [Summarizing the article And tweeting it](https://github.com/Neha-Setia/summarizingTheArticleAndTweetingIt) Journey, including demos, code, and more!

# Links
* [Data Science](https://developer.ibm.com/code/technologies/data-science/)
* [Analytics](https://developer.ibm.com/code/technologies/analytics/)
* [Python](https://www.python.org/)
* [Jupyter Notebooks](http://jupyter.org/)
* [IBM Watson Studio](https://www.ibm.com/cloud/watson-studio)

