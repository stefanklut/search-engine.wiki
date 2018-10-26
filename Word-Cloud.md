#### Where one can find the implementation:
[Word Cloud](https://github.com/stefanklut/search-engine/blob/master/search/el_search.py) lines: 172-179

#### This page will contain:
1. The description of the requirement we were given
2. How we implemented this part of the assignment
3. Why we implemented it in this particular way
4. Examples of what works, and what does not work (very well).
5. Evaluation of the quality of the implementation

#### 1. The description of the requirement we were given
In the word cloud, we represent the hits of a query with a wordcloud of up to 50 informative words. The wordcloud summarises what the collection has to say about the query.

#### 2. How we implemented this part of the assignment
For making the word cloud, we utilized the python package 'WordCloud'. We concatenated the entirety of the search results into a single string, which was then fed to the word cloud function. The output of this function was a .jpg image of a word cloud containing the most important words of all queries, which we uploaded to the SERP. We decided to make the background of the image transparent rather than black because it looked better on the page.

#### 3. Why we implemented it in this particular way
We used this package because we saw no sense in making a word cloud generating function ourselves when one already existed.

#### 4. Examples of what works, and what does not work (very well).
In the past the word cloud used to crash when there were no words present. Also, we had a word limit of 200 words previously, but this made the word cloud largely unreadable so we decided to limit it to 50 words. 

#### 5. Evaluation of the quality of the implementation
We are quite content with the final implementation of the wordcloud, because it displays the results exactly as we would like it to.