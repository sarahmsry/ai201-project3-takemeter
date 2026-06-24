**Community**
- I selected the music community due to it's diversity in terms of listeners and genres. There is enough variation in music genres and types of listeners that posts and discussions will always be diverse and easy to classify. 

**Labels**
- opinion: expresses a feeling, thought, or take on something with no evidence. 
- analysis: arguments or breakdowns with supporting evidence 
- artist_news: new releases, tours, events, etc.
- recommendation: "what should I listen to if ___" style posts 

**Hard Edge Cases**
A post that may fall into two labels include things like artist news posts that include opinions about the artist, music, tour, etc., or posts where someone's opinion on an artist may come off as an analysis due to seemingly supporting evidence that is actually cherry-picked and does not include context. 
*Example 1:*
The Caretaker’s “An Empty Bliss Beyond This World” is just as much conceptual art as it is a musical project. He also has a 6-album series titled “Everywhere At the End of Time” that will move you to tears. Essentially, Leyland Kirby took old ballroom dancing 78s from the pre world war 2 era and edited them in such a way to sound confused and circular. The point of the project is to put the listener in the head space of someone going through different stages of dementia. It’s quite harrowing in some spots, comedic in others and ultimately a brilliant perspective of something that has touched at least one person in our lives.

Give “Empty Bliss” a try! It has a vibe from the big ballroom scene from The Shining.

This one is difficult to classify because it could fall under three different labels but ultimately reads as a recommendation because it is using opinion and analysis as supporting evidence as to why someone should listen

*Example 2:*
Hunter Biden: "Sturgill Simpson is the greatest singer song writer out there right now in my opinion."

Difficult to classify because this is referiring to an artists opinion, however this should be considered artist news because people are concerned about who gave this opinion rather than the opinion itself

*Example 3:*
You should definitely know about the red clay strays who had their second album come out this year, they’re a country rock band and Leon bridges who is a great modern soul artist. These are my own personal taste but they’re very good. Sturgill Simpson as well, however all these artists had albums that came out this year so they probably won’t have a new record coming out in 2025 but you should definitely listen to all their discographies

Difficult to classify; includes opinion but is using their opinion to suggest their favorite artist to someone else

**Data Colllection Plan**
I will mainly use Reddit to collect my posts but use various different music subreddits like r/LetsTalkMusic, r/indieHeads, r/music, etc. I plan to collect around 50 posts per label. If any label is misrepresented after collecting the initial 200, I will return to find posts that can be stronger examples of each label and replace weaker ones in my dataset. 

**Evaluation Metrics**
I plan to use accuracy, performance, and recall for this specific use case. These three together will help me determine when the model is being too picky with it's labels, when it's overconfident, and when it misses posts for a specific label. I will potentially also use a confusion matrix to help me determine where the model is confusing specific labels, in this case most likely analysis and opinion.

**Definition of Success**
In this case, I would think this model is "good enough" once it is able to label posts accurately at least 86 percent of the time. 

**AI Tool Plan**
*Label stress-testing*: I will use Claude to help me stress-test my labels by asking it to give me 10 posts that sit between two labels and I will attempt to manually label them. 
*Annotation assistance*: I will do this manually, I will not use AI
*Failure analysis*: I will give Claude a list of failed predictions and ask it to identify patterns in those failed predictions



