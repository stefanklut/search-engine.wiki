#### Where one can find the implementation
[Faceted search back end](https://github.com/stefanklut/search-engine/blob/master/search/el_search.py) lines: 31-38

[Faceted search front end](https://github.com/stefanklut/search-engine/blob/master/search/search/templates/search.html) lines: 144-168

#### This page will contain:
1. The description of the requirement we were given
2. How we implemented this part of the assignment
3. Why we implemented it in this particular way
4. Examples of what works, and what does not work (very well).
5. Evaluation of the quality of the implementation

#### 1. The description of the requirement we were given
Provide Faceted Search next to the traditional list of results. For the "Reuters" collection, use the Category information as facet values.

#### 2. How we implemented this part of the assignment
We decided that we'd allow faceted searching through our data for 2 distinct categories:
1. Set a requirement for the creation date of the stack overflow question, either before or after.
2. Set a requirement for the score the question should have, the score provided would allways be the minimum score for the question.
We implemented the creation date requirement by adding a date search bar with 2 buttons in front of it. The buttons return either True or False depending on whether they were clicked of not. Whilst the date search bar would return, as expected, a date. This was all done using HTML and CSS (to prettify).
The score requirement was added using the HTML slidecontainer class. It was also decided to add a live update on the score selected using the slider. The slider was implemented using HTML and CSS (to prettify)
3. With ElasticSearch we used the range function to add filters to the search query using the "gte" or "lte" functions. The results will thereby be filtered to correspond to the period before or the period after a certain date.

#### 3. Why we implemented it in this particular way
We chose for these specific options because they were within our data, and seemed intuitive to want to add a search requirement for. Since both elements are columns in our CSV file, it was also a faceted search that was achievable within the limited time we had.
We decided to implement the buttons, the slider and the date search bar using HTML and CSS because that was the template we already used for the initial search bar. HTML and CSS combined had enough possibilities to add these features within it.

#### 4. Examples of what works, and what does not work (very well).
The options of before and after always work, and work well. Our implementation does not use a radio button in HTML and therefore, both buttons can be pressed at the same time. Our implementation follows logically, that when both buttons are pressed simultaneously no results are being filtered and the original search results are given.

#### 5. Evaluation of the quality of the implementation
We are very satisfied with how our faceted search ended up. We're happy that it not only works well, but also looks well. The work with HTML and CSS did take a lot of time, however we believe that this time was well spend considering the final product.