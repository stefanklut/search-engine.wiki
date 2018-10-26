#### Where one can find the implementation
[Timeline](https://github.com/stefanklut/search-engine/blob/master/search/el_search.py) lines: 51-78

#### This page will contain:
1. The description of the requirement we were given
2. How we implemented this part of the assignment
3. Why we implemented it in this particular way
4. Examples of what works, and what does not work (very well).
5. Evaluation of the quality of the implementation

#### 1. The description of the requirement we were given
Give next to a traditional list of results, a timeline in which you indicate how many hits there are over time.

#### 2. How we implemented this part of the assignment
We decided to aim for a barplot, which have the number of results per year on the y-axis and the year in which the question was created on the x-axis. Every result that is returned has a date, therefore we can count the number of questions that were created for the query that year. We use a dictionary with unique years as keys and integers as values.

#### 3. Why we implemented it in this particular way
We decided to plot the timeline the way we did because we believe it is the clearest way to show the exact amount of hits. We also tried to create a timeline per month but this did not add any value, since it showed mostly empty barplots. This is why we chose to plot the number of questions per year. We decided that a barplot was clearer than a graph, because the amount of questions created is always a concrete number. We figured that a stackoverflow user would be more interested in easily finding the most relevant periods for this query, instead of a graph where the incline and decline of the popularity of this query is shown.

#### 4. Examples of what works, and what does not work (very well).
The implementation we used made it so that only relevant years (years where a question was created) are shown. However, we decided that this would make the plot more clear. Our implementation would break when our database contained date-values with a different template. However, the database we used was very consistent, therefore we decided not to spend much time on these edge cases. The barplot works for every type of query, as long as there is at least one result. If there are no results, the plot will not be computed.

#### 5. Evaluation of the quality of the implementation
We expected that the implementation of a timeline would not be too difficult and it proved not to be as difficult. There were very few setbacks in the implementation of the timeline. The only difficulty that occurred was how to add a picture (barplot) to the webpage.