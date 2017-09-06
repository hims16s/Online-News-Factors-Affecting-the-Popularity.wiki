Welcome to the Online-News-Factors-Affecting-the-Popularity wiki!

Introduction
News  has  been  a  major  source  of  information  for  people. Through  the  years,  the  channels  of  propagating  news  have increased  manifold.  Be  it  newspapers,  broadcasting,  mobile applications or social media, a heavy focus has been placed on the  way  news  is  worded  and  presented.  With  the  increased ease of access and availability of the news on social media, it has now become viable for news reporting agencies to reach huge  masses  of  people.  Hence  these  agencies  are  focusing their  attention  on  trying  to  predict  news  popularity  before dissemination  of  news  articles.  Companies  like  Washington Post are currently engaged in analysing  data using AB tests to predict  which  headline  structure  makes  an  article  more popular.  Such  predictions  are  also  invaluable  to  journalists, politicians,  non-profit  organizations  and  activists  trying  to influence the views of people through social media campaigns.

Due  to  the  time  sensitive  nature  of  news  articles,  it becomes  essential  to  propagate  it  as  much  as  possible  and  as quickly  as  possible.  Predicting  the  popularity  of  news  articles based on  the number of shares it receives is thus an interesting and challenging task. The focus of this paper is to try and predict this popularity before the article is published. We study factors such  as  length  of  the  news  title  and  content, day of publishing, use of multimedia and polarity of words individually on the news popularity. Over the course of this paper, we will throw light on different statistical tests such as multiple regression and analysis of  variance  to analyze the effect of our  predictor  variables.  We then  combine  these  factors  based  on  the  previous  results  into  a model to observe the overall effect of our predictor variables on the number of shares.

Data Collection

The  Online  news  popularity  dataset  consists  of  a  set  of features about articles which were published by Mashable in a period of two years. We have retrieved this dataset from the UCI  Machine  Learning  Repository  [2].  The  dataset  was acquired  on  January  8,  2015.  It  was  originally  compiled  by several  authors namely Kelwin Fernandes, Pedro Vinagre and Paulo Cortez.

PROBLEM STATEMENT

A.  Research Questions

With  the  digital  media  advancing  day  by  day,  it  would  be helpful to know what captures the readers’ interest. We aim to answer the following research questions:
1.  What  is  the  effect  of  the  length  of  the  title  and content of a news article on its popularity?
2.  Does  the  day  of  publishing  (weekend  or  weekday) influence the popularity of an article?
3.  Does  the  presence  of  multimedia  increase  the popularity of the news articles?
4.  Does  negative  news  gain  more  popularity  ascompared to positive news?
5.  Do all the above-mentioned factors have a significant effect  on  the  number  of  shares  when  taken  into consideration together?

