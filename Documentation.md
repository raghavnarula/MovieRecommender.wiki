The application Recommends a user with a set of movies that they might like by considering the movies they have liked in the past and also considering the movies liked by other users that have a similar taste like them. There is also a comment section where the user can post their comments/views about the recommendation, these comments are taken by the system as a feedback a polarity analysis is performed on them - these comments(for each movie) along with their sentiment can be seen by a new user who is looking for recommendations.  

# Approaches:

Collaborative Filtering

Cosine Similarity 

VADER Sentiment Analysis 

Our Approach There are three main parameters to implement recommendation systems: 'movie name', 'Genre', and 'rating' . The model performs collaborative filtering on the basis of 'movie name' and 'rating'. Also, maps the similar 'genre' movies using cosine similarity. The ratings given by the user are also mapped into the ratings database and these rating scores and are then reused to filter out movies for the next users. 

The approach also uses VADER(is a lexicon and rule-based sentiment analysis library that is specifically attuned to detecting sentiments from human-fed texts). We use this to catch sentiments from the comments that the users post. 

Important Functions in the code 
1) recommendForNewUser - This function takes fetches the movie(s), for which the user wants similar recommendations and using the above methodologies described, and returns a list of recommended movies. 

2) getSentimentScores - This function accepts a piece of text as parameter and returns the sentiment of that text using VADER sentiment analysis as discussed above.  

Use Cases : Based on the Genre(Content-Based) : Let’s consider Lisa’s favorite genre is Horror and she has watched Annabelle and The Conjuring. So, now Lisa would be getting suggestions IT, Us and Get Out which are of the same Genre.

Based on the movies liked( Item - Item Collaborative Filtering) : Let’s consider Romeo has watched Seven and Shutter Island and he has rated both the movies 5/5. The Movie Database consists of : Seven - 5/5 Shutter Island - 5/5 The Prestige - 5/5 Inception - 5/5 Hitman - ⅖ So, according to the movie recommendation system, it uses Collaborative Filtering to get the movies from the database to get the movies which have a good rating and have been rated by a good number of users and then give the suggestion to Romeo with the movies : The Prestige, Inception.
Based on watch history ( User - User Collaborative Filtering ) : Let’s consider Romeo has watched Avenger’s Infinity War and has given a rating of 5. Now, let’s consider Juliet has watched movies Avenger’s Infinity War and Avenger’s Endgame and has rated both the movies very well (5/5). Now, according to the movie recommendation system, it uses Collaborative Filtering to get the movies from the other movies from different user’s with the highest correlation and good rating and gives the suggestion to Romeo to watch Avenger’s Endgame.