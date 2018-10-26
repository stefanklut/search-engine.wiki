#### Where to find this implementation
[advanced search](https://github.com/stefanklut/search-engine/blob/master/search/el_search.py) line: 96-118

#### This page will contain:
1. The description of the requirement we were given
2. How we implemented this part of the assignment
3. Why we implemented it in this particular way
4. Examples of what works, and what does not work (very well).
5. Evaluation of the quality of the implementation

#### 1. The description of the requirement we were given
Advanced search. Let a user be able to search in several fields, also in several fields simulteanously. Queries like "return articles with a title about XXX and which are about YYY in the period ZZZ" should be possible.

#### 2. How we implemented this part of the assignment
We used our own query manipulation syntax which can be used as follows:
* Initialize the advanced query with a "? ", question mark plus a white space.
* After this initialization, use <negation><key>=<word or year> pairs. We implemented three keys. "title", "body" and "year". The key decides in what part of the document the "word" must occur. A negation "!" can be added to say that a word must not occur in a specific way. When using the "year" key, you must enter a year in format YYYY. You are allowed to use multiple pairs as long as they are divided by whitespace.
* Example: ? title=R !title=sweave body=array year= 2010

#### 3. Why we implemented it in this particular way
We implemented a unique syntax because this implementation would cope very well with the ElasticSearch implementation we used. Due to time constraints we decided that we were only going to implement the AND operator and use white space to implement this operator.
#### 4. Examples of what works, and what does not work (very well).
The advanced queries work very well, however they only search by using the MUST or MUST_NOT operations in ElasticSearch. This implementation cannot search for multiple words at the same time, if you want to do this you would have to ask for instance: "? title=bayes title=theorem".
#### 5. Evaluation of the quality of the implementation
Implementing advanced search was a fairly simple task with our implementation of simple search. If deadlines were not a factor we would have liked to add a couple of things. We would have liked the possibility to use the OR operator, a way so that you could give a list of words to a pair in stead of multiple pairs for the same key. Overall we are happy with how well the advanced search performs and how consistently well it performs.