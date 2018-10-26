#### Where one can find the implementation
[evaluation](https://github.com/stefanklut/search-engine/blob/master/search/evaluation.py) lines: all

#### This page will contain:
1. The description of the requirement we were given
2. What were the guidelines for the judges
3. The queries with descriptions that we used
4. Reported precision and recall

#### 1. The description of the requirement we were given
Evaluate your results Let 2 persons assess the relevancy of the top 10 documents for 5 different queries. Compute Cohen's kappa. Determine the average precision at 10 for your system based on these 5 queries, and the two relevance assesments. Also plot the P@10 (for both judges) for each query, showing differences in hard and easy queries.
Describe clearly how you solved differences in judgements. 
Create your queries in the following format:
<topic number="6"  >
    <query>kcs</query>
    <description>Find information on the Kansas City Southern railroad.
    </description>

</topic>

<topic number="16"  >
    <query>arizona game and fish</query>
    <description>I'm looking for information about fishing and hunting
    in Arizona.
    </description>
</topic>
So, both provide the actual query, and a description of the information need that was behind the query. 
Give a small set of clear guidelines for judging the results, and let your judges follow these guidelines. 
It is far more interesting to have difficult queries (both for the search engine and for the judges) than to have queries on which all ten retrieved documents are relevant. So, try to create a good list of information needs. 
Change the ranking of your system, compute the average precision at 10 using your 5 queries, compare the results to your old system, and EXPLAIN what is going on.

#### 2. What were the guidelines for the judges
For our relevance judgement we chose to call a hit relevant if the question had the same meaning as we proposed in the queries we searched. A few extra guidelines were needed:
1. When there is doubt, do not count the hit as relevant.
2. When the hit uses outdated software, do not count the hit as relevant.
3. When the hit was written in incomprehensible English, do not count the hit as relevant.
4. In all other cases, count the hit as relevant.

#### 3. The queries with descriptions that we used
|Number|Query|Description|
|------|-----|-----------|
|1|plot coloured lines|How to plot different lines of a graph in different colours?|
|2|compute mean vector| How can someone compute the mean of a vector in R?|
|3|error in eval| What does the error message 'error in eval' mean and how to solve it?|
|4|read csv| How can I read and use the information stored in a csv file using R?|
|5|How to create a vector with random values| How can I create a vector with random values in R?|

#### 4. Reported precision
Cohens kappa: 0.7940691927512356 <br>
Average precision: 0.59
![Plot](https://github.com/stefanklut/search-engine/blob/master/Figure_1.jpeg?raw=true)