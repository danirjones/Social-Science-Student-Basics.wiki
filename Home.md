Welcome to the Social-Science-Student-Basics wiki!

This is a basics document style listing of my own notes and tools I have come in contact with thus far.








Quantitative Analysis of Culture
Using Millions of Digitized Books


01/21/2022


N-grams Overview


A 1-gram is a string
of characters uninterrupted by a space; this in-
cludes words (“banana”, “SCUBA”)b u ta l s on u m -
bers (“3.14159”) and typos (“excesss”). An n-gram
is a sequence of 1-grams, such as the phrases “stock
market” (a 2-gram) and “the United States of
America” (a 5-gram). We restricted n to 5 and lim-
ited our study to n-grams occurring at least 40
times in the corpus.
Usage frequency is computed by dividing the
number of instances of the n-gram in a given year
by the total number of words in the corpus in that
Year.


Example of how to use Google NGram Viewer. Look
up and dissociate different words with commas. Change
the actual scale of the words with (*#) formatting. Ie
“book,Gettysburg” versus “book,(Gettysburg*50). This
makes the trend of Gettysburg scaled up x50. This
helps measure and see the comparison and patterns
of each line.


You can also use the format: (word 1/ (word 2/word 1)) or 
(applesauce/(apple sauce/applesauce)). This percentage shows
If the usage percentage of applesauce increases or decreases
comparatively to the word apple sauce.


Example of how to compute usage frequency:


Usage frequency is computed by dividing the
number of instances of the n-gram in a given year
by the total number of words in the corpus in that
year. For instance, in 1861, the 1-gram “slavery”
appeared in the corpus 21,460 times, on 11,687
pages of 1208 books. The corpus contains
386,434,758 words from 1861; thus, the frequency
is 5.5 × 10^−5. The use of “slavery” peaked during
the Civil War (early 1860s) and then again during
the civil rights movement (1955–1968) (See figure1-B)


Measuring Widespread impact: (frequency >25% of peak). (See example of figure 2-B)












Doubling Time & Half Time


	Half Time: Half of the word frequency peak on the declining side (measured in years)
	Doubling Time: Half of the word frequency peak on the rising side (measured in years)




Lexical Dark Matter


As a result, we estimated that 52%
of the English lexicon—the majority of the words
used in English books—consists of lexical “dark
matter” undocumented in standard references (12).
	
Example of colloquial lexical dark matter:
	
	“Netflix and chill” and other newer additions to the popular colloquial ‘lexicon’





01/27/2022


Advanced N-grams Overview Cont’d


Listing of all possible corpora: https://books.google.com/ngrams/info#advanced)


Utilizing the Ngrams with two different languages
Example:(Cultural Revolution:eng_2019)*20,(文化大革命:chi_sim_2019)



Utilizing the Ngrams with different corpora and parts of speech
Example:(speed_VERB:eng_2019),(speed_NOUN:eng_2019),(speed_VERB:eng_gb_2019),(speed_NOUN:eng_gb_2019)

Utilizing the Ngrams in order to search for most frequently associated words:
Example: (soccer=>*_ADJ), this will show most associated adjectives with soccer

Shannon Entropy:
Ex. When the number grows, randomness increases, and thus the sample becomes more complex.

50/50 Percentage is highest shannon entropy such as a coin, because it is completely random, whereas other percentages would be slightly more predictable.

(fast_ADJ:eng_2019),(fast_NOUN:eng_2019),(fast_NOUN:eng_gb_2019), (fast_ADJ:eng_gb_2019),(fast_VERB:eng_2019)


02/01/2022

“Distant Reading” - Franco Moretti
Meant to analyze large amounts of literary texts. It it mean to be much more objective (with greater objectivity), and quantitative in and of itself. “We are all taught to read texts. What we now need to learn is how not to read them.”
Utilizes hypotheses without a thesis. “Hypotheses and samples are defined before conclusions are drawn.” - A Genealogy of Distant Reading
Possible tools: Network analysis, gephi analysis tool, topic modeling(co-occuring words to find topics via word clusters and the fixed number of word association patterns in a large group of texts),
Exercise example: Foreign affairs country foreign perception via literature. American eng 2019, Iran=>*_ADJ, Afghanistan=>*_ADJ


02/03/2022


“Close Reading” - Rudolph Flesch
Flesch Formula Used to Measure how complex an English text is. 
The simplest version of Flesch’s formula is a linear equation based only on the two variables of word shortness and sentence shortness: RE = 206.835 -.846wl - 1.015sl RE = Reading Ease, on a scale of 0-100, where 100 is very easy and 0 very difficult wl = the number of syllables per 100 words sl = the average number of words per sentence


Archive, Corpus, and Canon defined:
Archive: “the portion of published literature that has been preserved in libraries or elsewhere and that is now being increasingly digitized.
Corpus: “that portion of the archive that is selected, for one reason or another, in order to pursue a specific research project.”
Canon: “Canon or the classic refers to the best and most representative works in a literary or cultural tradition”
Second Order Redundancy: using a modification of Shannon’s measure of information load which determines the information content of each text by assessing how predictable each word to word transition is, given the range of possible transitions.
Metadata: “data about data”


Type-Token Ratio (TTR): Total number of UNIQUE words (types) divided by the total number of words (tokens) in a given segment of language. (this assesses the information content of each text by assessing how predictable each word-to-word transition is. (Generally discludes linguistic hedges in spoken examples). (One word sentence has 100% or TTR of 1) Useful word counter tool: https://wordcounter.net/


Vocab density: The longer the text, the likelier it is for the vocabulary density to decrease, as more words begin to repeat.


Written language has a lower TTR than spoken. Higher= more complex/random. Lower= less complex/random.


Note: when you read master works, they are written in a way that is closer to the spoken language, rather than in a formal way. Canon works are generally very close to written language.


02/08/2022


Important Tool: https://voyant-tools.org/
Readability index: the higher the number, the more difficult it is to read them.
Using default settings, you are able to analyze basic data sets about the text, word frequencies, etc. (correlations, collocates, etc.)


Vocabulary:


Text mining: The process of automatically deriving previously unknown information from written texts using computational techniques. Text mining tools facilitate researchers' discovery of patterns within structured data.
This is used to collect unstructured wording in structured format.


API (Application Programming Interface): A specification that allows software applications to communicate with one another. 
An API allows client programs to access facilities within an application.


Stopwords: words filtered out before or after processing of natural language data (text), usually words with little meaning such as “and,” “the,” “a,” “an”


Vocabulary density: a measurement of vocabulary usage in comparison to the length of a
document. Think of how many words will be read on average before a new word is
encountered. (For Moby Dick, a new word appears every 12 words!)


Distinctive words: High frequency words that are relatively unique to a particular document
(Only appears in Voyant when comparing multiple documents).


Correlation coefficient: calculated by comparing the relative frequencies of terms. A coefficient that approaches 1 indicates that values correlate positively, that they rise and fall together. Coefficients that approach 0 indicate little correlation. Approaching -1, terms correlate negatively (as one term rises, the other falls).


Topic Modeling: Topic modeling is a type of statistical modeling for discovering the abstract “topics” that occur in a collection of documents. Latent Dirichlet Allocation (LDA) is an example of topic model and is used to classify text in a document to a particular topic.


Principal Component Analysis: Principal component analysis (PCA) is a technique for reducing the dimensionality of such datasets, increasing interpretability but at the same time minimizing information loss. It does so by creating new uncorrelated variables that successively maximize variance.


02/22/2022


Midterm Study Guide:


Define Corpus: Collection of Text
Distant Reading versus Close Reading
N-Gram - used to find word frequency
Voyant Tools Basics
AntConc Basics (text mining tool to find distinct words and to find key/distinct words)
R programming basics (how to use R to process and see the frequency of words), use corlimit
Word association/correlation Ex. “health: good (.20), significant (.15)” 




03/01/2022


Basic sentiment analysis tool: https://monkeylearn.com/sentiment-analysis-online/


Over 1 (or 0?) means it is a positive correlation


Code listing for R text sentiment analysis: https://www.red-gate.com/simple-talk/databases/sql-server/bi-sql-server/text-mining-and-sentiment-analysis-with-r/


03/15/2022


Topic Modeling: “Provides a suite of algorithms to discover hidden thematic structure in large collections of texts.” (David Blei. 2012)


Topics: “recurring themes that are discussed in the collection — and the degree to which each document exhibits those topics.” — “patterns are tightly co-occurring terms'' — “a probability distribution over terms”


Topic has very little to do with frequency.


Probabilistic Modeling:  gives a flexible language for expressing assumptions about data and a set of algorithms for computing under those assumptions. With probabilistic modeling for the humanities, the scholar can build a statistical lens that encodes her specific knowledge, theories, and assumptions about texts. She can then use that lens to examine and explore large archives of real sources.


Generative Process: an imaginary probabilistic recipe that produces both the hidden topic structure and the observed words of the texts. Topic modeling algorithms perform what is called probabilistic inference. Given a collection of texts, they reverse the imaginary generative process to answer the question “What is the likely hidden topical structure that generated my observed documents?”


03/29/2022


Social Network Analysis: Social Network analysis takes as its starting point that social life is created primarily and most importantly by relationships and the patterns formed by these relations. (Alexandra Martin and Barry Wellman 2014)


Social Network: A set of socially relevant nodes connected by one or more relations.


Guiding Principles of Network Analysis:


Relations, Not Attributes - Individuals (and organizations, countries, Web pages, etc.) indisputably possess particular attributes. To study the effects of attributes such as race, gender or education – which are inherently contained within and not between actors – researchers sort individuals based on their attributes and determine which outcomes are disproportionately common to individuals with particular attributes. This endeavor treats causation as something that comes from within individuals, with common attributes acting independently on individuals to produce similar outcomes. 


Networks, Not Groups - Studying group membership as having a uniform influence on members only makes sense if membership itself is uniform: if every group member shares the same relation to the group. This is rarely the case. Even when something that would be recognised as a ‘group’ exists, some members are more or less committed, more or less tied to other group members, more or less identified with the group or more or less recognised by others as co-members of the group. For example, people affiliated with universities are sorted into departments, which could be treated as groups. However, to treat group membership as binary and thus uniform ignores distinctions between fulltime, adjunct, cross-appointed, visiting and emeritus faculty, to say nothing of students, staff and alumni. While one might argue that the department qua department has particular interests, the extent to which these interests are shared by department members and the extent to which department members influence one another's understandings of their own interests will vary. 


Relations in a Relational Context - Social network analysts study patterns of relations, not just relations between pairs. This means that while relations are measured as existing between pairs of nodes, understanding the effect and meaning of a tie between two nodes requires taking into account the broader patterns of ties within the network (Barnes, 1972). For example, while individual ties provide social support and companionship, the amount of support provided by one person to another is affected by the extent to which support network members know one another (Wellman and Frank, 2001). The nature of relationships between two people may also vary based on their relations with others. For example, understanding relations of support, jealousy and competition between siblings requires understanding and taking into account the relationship of each child to the parents. Parent-child relationships are similarly affected by the relationship each parent has with the other parent (Wellman and Frank, 2001). Thus, assuming that each pair acts independently hides network processes that are created by larger patterns in the network. For example, bridging is a structural condition where the tie creates a connection between previously unconnected portions of a network. A relationship between Romeo and Juliet constitutes a bridge between the Capulets and Montagues. To identify the tie as bridging, we must know the network of Verona elites well enough to know that the Capulets and Montagues are otherwise unconnected. 




Whole Network: Whole networks take a bird's-eye view of social structure, focussing on all nodes rather than privileging the network surrounding any particular node (see Hanneman and Riddle, this volume). These networks begin from a list of included nodes and include data on the presence or absence of relations between every pair of nodes. Two well-known examples are a network where nodes consist of all workers in a factory, showing who plays games with whom (Roethlisberger and Dickson, 1939) and a network of actors appearing on film or television, showing who has co-starred with whom (Watts, 1999). 


Ego Network: Egocentric network data focus on the network surrounding one node, known as the ego (see Hanneman and Riddle, this volume). Data are on nodes that share the chosen relation(s) with the ego and on relations between those nodes. Although these networks could extend to the second-order ego network, or nodes sharing relations with nodes related to the ego (e.g., friends of friends), in practice, first-order ego networks are the most commonly studied (e.g., Wellman, 1979; Marsden, 1987; Fischer, 1982a; Campbell and Lee, 1992).


One Mode Network: One-mode network data can be derived from two-mode network data by extracting relations that consist of comembership/co-attendance or relations based on having members of attendees in common (Breiger, 1974). For example, the network of actors who have appeared in movies together (Watts, 1999) is a one-mode network, in which nodes are actors and actors are connected to one another if they have both appeared in a movie or television show together 


Two Mode Network: “relations consist of things…that cannot exist between the nodes of the same type” 
Ex.  In these two-mode networks or affiliation networks, relations consist of things such as memberships or attendance at events that cannot exist between nodes of the same type: a person can attend an event or belong to an organization, but a person cannot attend or belong to another person and an event cannot attend another event (see Borgatti and Halgin, this volume). 




03/31/2022


Network Analysis and Text Mining Tools:

Network analysis, a method drawn from sociology, but now widely applied, maps connections among data in a structured set and offers the ability to execute thematic or bibliographic approaches that combine the macro and micro. It helps analyze the theme that close reading might miss.

Gephi can use a topology filter to show an ego network and modify it to display a depth (degree of separation) between 1 and 3. While viewing an ego network in Gephi, with the node sizes reset to represent degree within the smaller context, we can again mouse over different nodes within it so as to highlight their immediate connections. Figure 4 shows us the ego network of Death, with the micronetwork that emerges when mousing over the Short Story node

Using the Voyant Tools online suite for analyzing corpora,20 we can see the chronological surges in word frequency throughout the entire Little Review corpus held at the MJP. A spike in word frequency for a given issue might mean that we are more likely to generate scriptons for concepts related to that word, though it is by no means a certainty. The Voyant Word Trends tool, which generates a chronological line graph of word frequencies, can suggest places to investigate more closely for emergence. As a brief example, see the Voyant corpus of The Little Review from its beginning in March 1914 through winter 1922 (the entire MJP holding).

Distant-reading the Little Review corpus in this way challenges the assumption that the magazine avoided morbid subject matter, which was one of the factors that initially made the September 1918 issue stand out as a point of interest.


04/05/2022


Guest Lecture by Dr. Jessica Otis from George Mason University


“That said, if you'd like them to practice generating their own datasets as part of your larger course goals, there are two good ways to generate Twitter datasets that aren't too much additional work.  One is by using Hawksey's TAGS spreadsheet<https://linkprotect.cudasvc.com/url?a=https%3a%2f%2ftags.hawksey.info&c=E,1,xZsmXYuCoI7jVopNTfaong8g_yOrvrThsk6h_5buLr8JkAGEyaUXNoegsAblU4uSO7TnBE4frXWLh0EpZXVWM0TFzil6lIVfLAZpKfIMRAeGPo6OHN0yrLaHnPUc&typo=1> to set-and-forget data collect on search terms or hashtags of interest.  I have a bunch of python code<https://github.com/jmotis/twitter-networks> I created to then transform the archive sheet into network form, which requires a little bit of command-line know how (just enough to run the python script) to use but is pretty easy.  The other way to generate Twitter network data is by using the Gephi TwitterStreamingImporter (which requires API credentials but works within Gephi and is a good way to introduce them to Gephi plugins and let them see that it's possible to expand the base functionality). "


Twitter and Network Analysis Guest Lecture:


Structuring a Twitter Network: 
Guiding Questions - 


What are your nodes? What are your edges? (hashtags, multiple hashtags, pairings of association, timeline, type of users using specific hashtags, linguistic borders on a basis of language?)
Is your network k-partite (math algorithm focused) or unipartite (recommended with Gphi)?
Is your network connected? How many components can it have?
Is your network directed or undirected (ie hashtags)?
Do you allow self loops (ie replying to your own tweets) ? Multiple edges? Weighted edges? - Subtle impact on analysis
What quantitative and qualitative attributes do your nodes and edges have?


How to get primary data, to a physical data set?


Tags.hawksey.info (download TAGS v6.1), the data set will continue to update itself for a guided timeline.  (TAGS Menu on excel/google sheets to “run now”)


github.jmotis/twitter-networks for building programming to use.


Twitter Streaming Importer: Search  (past 5 days) vs Streaming API (live updates within itself)
Command Line (Tweepy, for python and twitter programming/code)


Ethics: by using the event sponsored hashtags, it means that there are no variant/sub-hashtags, and so that personal conversations outside of the realm of the event, are protected.


Graph Density: How Tightly nit the specific community is.


“The way you visualize a network, has no impact on how you can analyze it.”


Analyzing a Twitter Network: 


Guiding Questions - 


Who knows the most people? Centrality.
Who knows the most highly connected people HITS/PageRank
How many disconnected subnetworks are there? Connected Components?
Are there any smaller cliques or “communities” within the network? modularity NOTE: When running modularity, there is always an element of randomness, based on the ‘movement of specific nodes’ when looking at modularity classes. Modularity class can be like a smaller, tighter-nit community within the largest groups.
How to Identify which accounts/nodes, if taken down or out of the network, might have the ability to collapse the entire network? (This is how Twitter battled misinformative about covid, and this is how security agencies are interested in tracking cyber-terrorists as well)


Jaccard Indices: How to formulate comparing modularity classes and one self-identified group by using Jaccard Indices (intersection divided by the union base formula). She uses these to calculate the overlap between Digital Humanities and Early Modernists.
“studying the flow of information”


04/14/2022


Geographic Modeling:


Palladio: http://hdlab.stanford.edu/palladio/


Palladio Manual: https://github.com/miriamposner/palladio_workshop/blob/master/151118%20Getting%20started%20with%20Palladio.pdf




Palladio, like Gphi, needs structured data. It is best to build an excel or csv (MAC) file, with headers, and just drag and drop the entire file into the load screen as well.
