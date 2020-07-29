## Table movies ##
```javascript
TABLE "movies" (
	"movieId"	INTEGER,
	"name"	TEXT,
	"rating"	REAL,
	"year"	INTEGER,
	"genres"	TEXT,
	"votes"	INTEGER,
	PRIMARY KEY("movieId")
);
```

## Table genres ##
``` javascript
TABLE "genres" (
	"genreId"	INTEGER,
	"movieId"	INTEGER,
	"genre"	TEXT,
	PRIMARY KEY("genreId" AUTOINCREMENT)
);
```