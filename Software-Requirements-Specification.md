This application aims to make a social network analysis over COVID-19 posts on Twitter. 

## Functional Requirements

1. Tweets related to COVID-19 should be analyzed. 
2. User profiles should be kept.
	> 2.1 Users must login to system before accessing anything.

	> 2.2. Profiles should be password protected.

	> 2.3. A valid e-mail address must be provided.
3. User should be able to choose the time interval for analysis.
4. Application should stream data from Twitter API.
5. Collected data must be analyzed and results must be presented to user.
	> 5.1 A sentiment analysis is performed.

	> 5.2 Results should be positive/negative/neutral.

	> 5.3 Results should be visualized on the page.
6. Most common words in all tweets should be determined.
	> 6.1 Stop words must be excluded from the results.

	> 6.2 Results should be visualized on the page.
7. Concurrency graph should be created.  
	> 7.1 Only entities that can be extracted from the posts should be considered.

	> 7.2 Results should be shown as a network on the page.
8. User information and profiles of the posters should not be disclosed on the app.

## Non-functional Requirements

1. The application must be a web application.
2. The data source must be the Twitter API.
3. GitHub must be must for version control.
4. GitHub Wiki must be used for documentation.
5. Python must be used as the programming language.
6. Django must be used as the web framework.
7. PostgreSQL must be used for relational database needs.
8. MongoDB must be used as the NoSQL database, for the unstructured / semi-structured data.
9. The application should be containerized, using Docker. 
10. TagMe should be entity linking.

## Scenarios and Mockups

Firstly, the user will need to login, as shown on Figure 1. Username and password will be asked. If the user has forgotten the password, a random password that is generated will be sent to user via e-mail. If everything is alright, user will be logged in to the system.

![login](https://github.com/melisMirza/SWE573_project/blob/main/Visuals/mockup_login.PNG)
                        _Figure 1: Login page._
 

If they are a new user, they will need to sign up from the screen on Figure 2. The user will be asked to choose a username and password, give a valid e-mail address and give their preference on whether they want daily mails or not. 

![login](https://github.com/melisMirza/SWE573_project/blob/main/Visuals/mockup_signup.PNG)
                                              _Figure2:Sign up page._


When the application opens, the user is presented with the analysis of the prior day. The user than may choose a different time interval and location for the analysis. The available locations will be Turkey and United States. The content of the analysis is the same for both the opening screen and the screen for the selected time interval.

On the top of the page there is the calendar and the location options. Once the analysis is complete, the data outputs are on concurrency graph, a chart for sentiment analysis results and a frequency graph for words. Also, on the left side, there will be the trending topics of the day and the headlines of events from that day to make a better sense of the results. Finally, a summary of posts (date,text, sentiment result, retweets/likes..) will be presented on a  table. The results will be available for export if desired. 
 
![login](https://github.com/melisMirza/SWE573_project/blob/main/Visuals/mockup_main.PNG)
_Figure 3: Main page._


## Glossary