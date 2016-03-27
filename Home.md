**Version: 0.1**
**Date: 27 March 2016**
http://delanover.com/2016/03/27/twitterfingerprinting-tool-for-python-library/

## Introduction
This library was made to extract information about Twitter accounts so it can be used in bigger projects if needed.

## Before using the library
This library does not use the Twitter API. Instead, it parses with regexps the website, which means that you will not have any limitation due to the API but if they change something, it may not work properly. However, it can be easily adapted when they change something.

## Main functions, variables and examples
**obtainLastTweets(fromTweetId="",limit=0,limitDate=0,verbose=True)**
This function allows you to collect all the tweets you are interested in. You usually have to call this function first. Arguments:
* fromTweetId: You can start to collect tweets from a certain tweet. For example, you know that a user has written 10 tweets whose ids are 1,2,3...10. If you want to get all tweets except the last (most recent) 3 tweets, you can set this as 3.
* limit: How many tweets do you want to collect in total
* limitDate: Limitation in terms of date. This date is given in epoch/Unix format.
* verbose: It will show the progress of some of the processes. It usually takes time, so it is good to decide if you want to have some feedback of what is going on.

**getHistograms()**
This function will return 3 histograms which classify tweets depending on the time they were written. Retrieved histograms are "month histogram", "weekday histogram" and "hour histogram". The first one is a list of 12 ints in which each number represents the amount of tweets in that month. The same can be applied to the "weekday histogram". In case of "hour histogram" we have a list of seven lists. Each of this seven lists is a day of the week, and in this day-list you have 24 bins, each of them representing the hour when the tweet was created.

**getPicturesLinks(amount=0,includeRTs=1,savePath="",namePictures='',verbose=1)**
This function will retrieve a list of pictures (the url). It is important to note that it has to be called after the function "obtainLastTweets". Arguments:
* amount: Amount of tweets with pictures (a tweet may have more than one picture) you want to collect.
* includeRTs: Whether you want to include pictures of the RTs
* savePath: Path of the folder where you want to save the pictures (if wanted)
* namePictures: "inverse" (The most recent picture will be named with the higher number), preserve (Pictures will not be renamed), otherwise the most recent picture will be named as 1, and so on.
* verbose: Verbosity.

**screenname**
The screen name is stored in this variable

**tweets**
Dictionary of all the tweet collected.
Keys: "hashtags", "mentions", "date", "id", "lang", "text", "data", "rtsandlikes", "isrt", "geo", "images".

**length**
Amount of tweets stored

## Examples
Get all the images uploaded from a specific user:

`from TwitterFingerprint import TwitterFingerprint`

`tw = TwitterFingerprint("google")`

`tw.obtainLastTweets() # Get all tweets`

`tw.getPicturesLinks(savePath="images/",includeRTs=0)`

Get the language, hashtags, and text (tweet) of the last 30 tweets:

`from TwitterFingerprint import TwitterFingerprint`

`tw = TwitterFingerprint("google")`

`tw.obtainLastTweets(limit=30,verbose=False)`

`for tweet in tw.tweets:`

`	print(tweet["lang"],tweet["hashtags"],tweet["text"])`

Get three histograms (months, weekdays, hours) of the last 500 tweets. Interesting when analyzing when someone is using Twitter.

`from TwitterFingerprint import TwitterFingerprint`

`tw = TwitterFingerprint("google")`

`tw.obtainLastTweets(limit=500)`

`[histMonths,histWeekdays,histHours] = tw.getHistograms()`