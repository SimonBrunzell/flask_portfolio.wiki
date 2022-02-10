## Program
The program will be a movie recommendation tool that takes input from the user and presents them with a list of recommended movies based on their input choices. 

## Input:
The program will take input from the user to be used in the program. Two inputs will be taken 
1. A list of movie genres the user has an interest in. 
2. A movie, for the user to get recommendations similar to it. 

## Data Collection
The program will make use of a few csv files, which contain data about movies, their ratings, and the genres. Dictionaries will be used to store the output before they are returned. 

## Procedures
Procedures will be used to mathematically determine how similar a movie is to what the user is looking for. Iteration will include iterating through the database. Selection will include determine whether the movie in question is qualified (sufficient ratings and sufficient genres in common). This procedure will take a movie title and/or a list of genres as a parameter, and will return a dictionary that contains movies and their corresponding similarity values (Consine similarity is likely). 

## Algorithm
Described above. 

## Output
The program backend will output a dictionary. An API to either IMDB, TMDB, or Letterboxd, will be used to get more information about the selected movies (posters, descriptions, etc). A dictionary with this information will be passed to the frontend html, where a list of all the movies will be displayed on the users screen. 