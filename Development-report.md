## Parsing pubdate from html pages
There are a probably place for us to get the publish date of the page we are looking at. It is the pubdate property in the meta tag.  
Details in this passage: [Blog about pubdate retreiving](http://blog.webhose.io/2015/12/13/articles-publication-date-extractor-an-overview/)

***

## Look into Yahoo search api
As we looking into yahoo search api, we can see on their documentation:
![example response from yahoo search]( https://raw.githubusercontent.com/DarkAngelZT/CarbonDate/master/docs/yahoo_doc.png )
Which shows potential use in our tool. 
If this \<date\> tag indicates crawled date or discovered date of each link,  
then it may be used as another service to look up in our carbon tool.

***
## Why we cannot use those "topsy alternatives"
Topsy is down since apple bought it. Yes, we all know this.  
But if you search 'topsy alternative' on the google, you will get a lot web  
site claim that they can be next topsy.  
Unfortunately we cannot use them in our tool.  
Below are 2 snapshot from two "topsy alternatives":  
_keyhole.co_  
![keyhole pic](https://raw.githubusercontent.com/DarkAngelZT/CarbonDate/master/docs/keyhole.png)
  
_tweetbinder_
![tweetbinder pic](https://raw.githubusercontent.com/DarkAngelZT/CarbonDate/master/docs/tweetbinder.png)
  
We can see although these are very good statistic tools for analysing tweets,  
we are looking for raw tweets, which allow us to retrieve post date of them.  
However, there are no place or fields of earliest date or discover date on those sites.  
And topsy was the site that enable us to get raw tweets from old time, rip..  

***
