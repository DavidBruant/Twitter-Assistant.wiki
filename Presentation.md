

Twitter Assistant is a Firefox addon that improves the Twitter web user experience.

## History

The idea started in @DavidBruant's head around **May 2013**. The original motivation was trying to help the Twitter user make an easier decision when wondering "do I want to follow this person?". Indeed, after a while, the decision to follow one more person can lead to more timeline noise than signal.

And Twitter does not really help answering that question. Indeed the few informations provided (number of followers/followees, number of tweets, recent tweets, user bio) do not make it easy to understand a person account. Among other things, it's hard to answer the following questions:
* Does the person tweet a lot or little?
* Does the person tweets regularly or by bursts?
* What is the person tweets made of? Is it more retweets? Does the person shares links or only their opinion?
* What are the person most recurrent topics? The bio can help here sometimes as much as it may not either...
* In which languages does the person tweet on?
* etc.

The addon remained more or less of an idea until **March-May 2014** when it became the right excuse for @Glovesmore to start learning code and our friendship to develop[.](https://soundcloud.com/capt-lovelace/railroad-club).

@DavidBruant then convinced @Twikito, Idewan, Bordeaux Invest and Bordeaux Métropole to partner to apply for [public funding by the Région Aquitaine](http://numerique.aquitaine.fr/Appel-a-projets-2014-Usages) in **June 2014**. The former would be working on the visuals and the others as beta testers. He was granted 10k€ to move the project forward.

**End of 2015**, the project was at a somewhat satisfactory state of termination, but was really hard to use because of the chosen architecture (every user needs to create a Twitter app and Twitter has made sure this part is unnecessarily hard).

**Early 2016**, change of architecture; the addon will be easy to use (at the cost of @DavidBruant having to pay for a server and performance being slightly worse). Expect a 2.0 very soon.


## Why an addon

Services that analyze a Twitter profile are legion on the web. However for the daily usage, having to go to a different website every time you want to know about a user is annoying. It'd be better if the metrics about the user was embedded through their natural use of Twitter. An browser addon is the way to achieve that. Note that it'll be between hard and impossible to do the same on a native mobile app.

Twitter Assistant starts as a Firefox addon, but nothing prevents it from being adapted to a Chrome addon. The goal for now (March 2016) is to make an amazing experience on Firefox and later port to Chrome.



### Follow-ups

* Getting Twitter data from an addon 
    * (scrap => illegal)
    * (from addon which speaks directly to Twitter API)
        * (Requires user to create a Twitter app)
            * (tried to automate, but dev.twitter.com is reluctant. App require a phone number anyway)
        * (Ideally: like Github personal access token, because a user and a developer aren't that much different)
    * (from addon via a server)


