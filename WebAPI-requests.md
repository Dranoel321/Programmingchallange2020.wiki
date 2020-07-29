## Year Query ##

/moviesapi/yearquery?year=_year&offset=_offset

Method GET:

Return a maximum of 10 movies that where launched in the _year starting at _offset.

Response:
```javascript
[{
	"Name": "#SCREAMERS ",
	"Genres": "Horror",
	"Votes": 3,
	"Rating": 2.33333333,
	"Year": 2016
}, {
	"Name": "'63 Boycott ",
	"Genres": "Documentary",
	"Votes": 1,
	"Rating": 4.5,
	"Year": 2016
}, {
	"Name": "10 Cloverfield Lane ",
	"Genres": "Thriller",
	"Votes": 3660,
	"Rating": 3.71461749,
	"Year": 2016
}, {
	"Name": "100 Streets ",
	"Genres": "Drama",
	"Votes": 10,
	"Rating": 2.95,
	"Year": 2016
}, {
	"Name": "100 metros ",
	"Genres": "Drama",
	"Votes": 11,
	"Rating": 3.40909091,
	"Year": 2016
}, {
	"Name": "1000 Rupee Note ",
	"Genres": "Drama",
	"Votes": 2,
	"Rating": 3.5,
	"Year": 2016
}, {
	"Name": "11 September Vragen ",
	"Genres": "Documentary",
	"Votes": 0,
	"Rating": 0.0,
	"Year": 2016
}, {
	"Name": "11.22.63 ",
	"Genres": "Drama, Thriller",
	"Votes": 215,
	"Rating": 3.65581395,
	"Year": 2016
}, {
	"Name": "11:55 ",
	"Genres": "Crime, Drama",
	"Votes": 5,
	"Rating": 3.2,
	"Year": 2016
}, {
	"Name": "12 Feet Deep ",
	"Genres": "Thriller",
	"Votes": 10,
	"Rating": 2.8,
	"Year": 2016
}]
```

## Year Count ##

/moviesapi/v1/yearcount?year=_year

Method GET:

Return an integer value that is the number of movies that were launched on that year.



## Genre and Year Query ##

/moviesapi/v1/genreyearquery?year=_year&query=_query

Method GET:

Return a maximum of 10 movies that where launched in the _year and of that _genre starting at _offset.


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