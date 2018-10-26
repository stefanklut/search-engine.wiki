#### Where to find the implementation
[The back end part](https://github.com/stefanklut/search-engine/blob/master/search/el_search.py) lines: 82-95 and 138-169

[The front end part, HTML code](https://github.com/stefanklut/search-engine/blob/master/search/search/templates/search.html) lines: 136-143 and 171-204

[The front end part, Python code](https://github.com/stefanklut/search-engine/blob/master/search/search_engine/views.py) lines: all

#### This page will contain:
1. The description of the requirement we were given
2. How we implemented this part of the assignment
3. Why we implemented it in this particular way
4. Examples of what works, and what does not work (very well).
5. Evaluation of the quality of the implementation

#### 1. The description of the requirement we were given
Search as we know it from Google. Give a result page (SERP), with links to the documents and some description of each hit.

#### 2. How we implemented this part of the assignment
For this requirement we turned to elastic search, which is a tool that should make building a complex and powerful search engine a little bit easier.
After the search engine itself was up and running we needed to create a front-end to portray the results to. This we acquired using Django, a web-application framework that is designed to make creating your own website a lot more easy. Using Django we set up a server which could return the query provided by the user to our python files, so that we could actually perform the search task.

#### 3. Why we implemented it in this particular way
We used elastic search partially because it was required. However, whilst using Elastic search we realized that it is in fact a very powerful tool. Though getting a hang of how to program with it posed us a challenge, it ended up being a rather handy tool.
We chose to use Django because it was recommended to us by the TA. We found guideline steps on how to create a search engine using Django and managed to get it up and running with relatively few problems, these guideline steps were another reason to chose Django, since it would help to speed up the programming process.

#### 4. Examples of what works, and what does not work (very well).
Simple query's (short and clear) work very well, however when we add noise to the query, the search engine becomes gradually worse. Also words that occur in a lot of questions may cause some trouble, for instance: "List" or "Random".
#### 5. Evaluation of the quality of the implementation
In the beginning we had a lot of trouble with coping with the ElasticSearch syntax. This work and research did not feel very rewarding. Once we finally understood after many hours of trial and error, we managed to pace up significantly and quite easily deliver a good simple engine. Working with a local web page was quite stressful considering our lack of experience.