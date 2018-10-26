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
* Initialize the advanced query with a "! ", exclamation mark plus a white space.
* After this initialization, use <negation><key>=<word or year> pairs. We implemented three keys. "title", "body" and "year". The key decides in what part of the document the "word" must occur. A negation "!" can be added to say that a word must not occur in a specific way. When using the "year" key, you must enter a year in format YYYY. You are allowed to use multiple pairs as long as they are divided by whitespace.

#### 3. Why we implemented it in this particular way

#### 4. Examples of what works, and what does not work (very well).

#### 5. Evaluation of the quality of the implementation