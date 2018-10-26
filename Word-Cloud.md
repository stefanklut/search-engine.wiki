#### This page will contain:
1. The description of the requirement we were given
2. How we implemented this part of the assignment
3. Why we implemented it in this particular way
4. Examples of what works, and what does not work (very well).
5. Evaluation of the quality of the implementation

#### 1. The description of the requirement we were given
In the word cloud, we represent the hits of a query with a wordcloud of up to 50 informative words. The wordcloud summarises what the collection has to say about the query.

#### 2. How we implemented this part of the assignment
For making the word cloud, we utilized the python package 'WordCloud'. We concatenated the entirety of the search results into a single string, which was then fed to the word cloud function. The output of this function was a .jpg image, which we uploaded to the SERP.

#### 3. Why we implemented it in this particular way
We used this package because we saw no sense in making a wordcloud generating function ourselves when one already existed.

#### 4. Examples of what works, and what does not work (very well).


#### 5. Evaluation of the quality of the implementation