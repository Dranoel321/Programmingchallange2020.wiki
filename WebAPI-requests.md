## Year Query ##

/moviesapi/yearquery?year=_year&offset=_offset

Method GET:

Return a maximum of 10 movies that where launched in the _year starting at _offset.

### Example:

Params:
```
year=1979&offset=30
```
Response:
```javascript
 [{
 	"Name": "Associate, The (Associé, L') ",
 	"Genres": "Comedy",
 	"Votes": 33,
 	"Rating": 2.8030303,
 	"Year": 1979
 }, {
 	"Name": "Autumn Marathon ",
 	"Genres": "Comedy, Drama",
 	"Votes": 61,
 	"Rating": 3.80327869,
 	"Year": 1979
 }, {
 	"Name": "Baby Love ",
 	"Genres": "(no genres listed)",
 	"Votes": 0,
 	"Rating": 0.0,
 	"Year": 1979
 }, {
 	"Name": "Baby Snakes ",
 	"Genres": "(no genres listed)",
 	"Votes": 9,
 	"Rating": 3.33333333,
 	"Year": 1979
 }, {
 	"Name": "Babylon XX ",
 	"Genres": "Drama",
 	"Votes": 2,
 	"Rating": 2.75,
 	"Year": 1979
 }, {
 	"Name": "Ball Lightning ",
 	"Genres": "Comedy",
 	"Votes": 2,
 	"Rating": 3.0,
 	"Year": 1979
 }, {
 	"Name": "Baton Baton Mein ",
 	"Genres": "Comedy, Drama, Romance",
 	"Votes": 1,
 	"Rating": 3.0,
 	"Year": 1979
 }, {
 	"Name": "Bear Island ",
 	"Genres": "Action, Adventure, Mystery, Thriller",
 	"Votes": 6,
 	"Rating": 3.58333333,
 	"Year": 1979
 }, {
 	"Name": "Beauty and the Beast ",
 	"Genres": "Drama, Fantasy, Horror, Romance",
 	"Votes": 14,
 	"Rating": 3.57142857,
 	"Year": 1979
 }, {
 	"Name": "Being There ",
 	"Genres": "Comedy, Drama",
 	"Votes": 6281,
 	"Rating": 3.9737303,
 	"Year": 1979
 }]
```

## Year Count ##

/moviesapi/v1/yearcount?year=_year

Method GET:

Return an integer value that is the number of movies that were launched on that _year.



## Genre and Year Query ##

/moviesapi/v1/genreyearquery?year=_year&genre=_genre&offset=0

Method GET:

Return a maximum of 10 movies that where launched in the _year and of that _genre starting at _offset.

### Example:

Params:
```
_year=2015&genre=Crime&offset=0
```
Response:
```javascript
[{
	"Name": "10 Cent Pistol ",
	"Genres": "Crime, Thriller",
	"Votes": 7,
	"Rating": 1.35714286,
	"Year": 2015
}, {
	"Name": "6 Ways to Die ",
	"Genres": "Action, Crime, Thriller",
	"Votes": 5,
	"Rating": 3.6,
	"Year": 2015
}, {
	"Name": "Absolution ",
	"Genres": "Action, Adventure, Crime, Thriller",
	"Votes": 13,
	"Rating": 1.76923077,
	"Year": 2015
}, {
	"Name": "Alto ",
	"Genres": "Comedy, Crime, Romance",
	"Votes": 1,
	"Rating": 5.0,
	"Year": 2015
}, {
	"Name": "An Off-Day Game ",
	"Genres": "Crime, Drama, Mystery",
	"Votes": 2,
	"Rating": 2.5,
	"Year": 2015
}, {
	"Name": "Anna ",
	"Genres": "Crime, Drama, Thriller",
	"Votes": 2,
	"Rating": 3.25,
	"Year": 2015
}, {
	"Name": "Anti-Social ",
	"Genres": "Crime",
	"Votes": 8,
	"Rating": 2.625,
	"Year": 2015
}, {
	"Name": "Argo 2 ",
	"Genres": "Action, Comedy, Crime",
	"Votes": 2,
	"Rating": 4.0,
	"Year": 2015
}, {
	"Name": "Assassin ",
	"Genres": "Crime, Thriller",
	"Votes": 4,
	"Rating": 2.875,
	"Year": 2015
}, {
	"Name": "B ",
	"Genres": "Crime, Drama",
	"Votes": 2,
	"Rating": 3.5,
	"Year": 2015
}]
```

## Genre and Year Count ##

/moviesapi/v1/genrecount?year=_year&genre=_genre

Method GET:

Return an integer value that is the number of movies that were launched on that _year and of the given _genre.


## Top K Query ##

/moviesapi/v1/topkrating?K=_K&offtset=_offset

Method GET:

Return a maximum of 10 movies which are the _offset-th to (_offset + 10)-th movies ordered by the rating, the value K is passed to limit the total number of movies.

### Example:

Params:
```
K=45&_offset=10
```
Response:
```javascript
[{
	"Name": "Christmas Angel ",
	"Genres": "Comedy, Drama, Romance",
	"Votes": 2,
	"Rating": 5.0,
	"Year": 2009
}, {
	"Name": "Christmas on Salvation Street ",
	"Genres": "(no genres listed)",
	"Votes": 2,
	"Rating": 5.0,
	"Year": 2014
}, {
	"Name": "Civilisation ",
	"Genres": "(no genres listed)",
	"Votes": 2,
	"Rating": 5.0,
	"Year": 1969
}, {
	"Name": "El camino ",
	"Genres": "Drama",
	"Votes": 2,
	"Rating": 5.0,
	"Year": 2008
}, {
	"Name": "FB: Fighting Beat ",
	"Genres": "Action",
	"Votes": 2,
	"Rating": 5.0,
	"Year": 2007
}, {
	"Name": "Final Recourse ",
	"Genres": "Drama, Thriller",
	"Votes": 2,
	"Rating": 5.0,
	"Year": 2013
}, {
	"Name": "Foster ",
	"Genres": "Documentary",
	"Votes": 2,
	"Rating": 5.0,
	"Year": 2018
}, {
	"Name": "Genius on Hold ",
	"Genres": "(no genres listed)",
	"Votes": 2,
	"Rating": 5.0,
	"Year": 2013
}, {
	"Name": "Going Attractions: The Definitive Story of the American Drive-in Movie ",
	"Genres": "Children, Documentary",
	"Votes": 2,
	"Rating": 5.0,
	"Year": 2013
}, {
	"Name": "It Ain't Hay ",
	"Genres": "Comedy",
	"Votes": 2,
	"Rating": 5.0,
	"Year": 1943
}]
```