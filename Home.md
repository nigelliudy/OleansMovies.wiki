Welcome to the OleansMovies wiki!

Here is a link to the wiki page [GitHub Pages](https://github.com/nigelliudy/OleansMovies/wiki/Home)

# Quick start

As a quick start guide, this application can be tested at "http://localhost:6600/ui/playground"
![image](https://github.com/nigelliudy/OleansMovies/assets/166240092/fbca2fa9-ba01-411e-b5c7-44a393ce893b)

Run the highlighted application project (silo local) before browsing to the playground UI.

![image](https://github.com/nigelliudy/OleansMovies/assets/166240092/8172930d-b247-47a1-8c3d-5961d3f7fdff)

# GraphQL playground queries and variables

## Use the following as example queries in playground

```
query Home {
    home_top_5 {
      name,
      rate,
      image
    },
    movies_list(type: "search", search_name: "Dark Knight") {
      id,
      key,
    	name,
      description,
      genres,
      image
    }
}

query Movies_List {
    home(top: 2) {
      name,
      image,
      rate
    },
    movies_list(type: "list") {
      name
    }
}

query Movies_Search($searchName: String!) {
    movies_list(type: "search", search_name: $searchName) {
      name,
      description,
    },
}

query Movies_Genre($searchGenre: String!) {
    movies_list(type: "filter_by_genres", search_genres: $searchGenre) {
      name,
      description,
    	genres,
      rate,
      image
    }
}

mutation Create_Movie($newMovie: MovieInput!) {
    create(movie: $newMovie) {
      id,
      name,
      genres
    }
}

mutation Update_Movie($updateMovie: MovieInput!) {
    update(movie: $updateMovie) {
      id,
      name,
      genres
    }
}

query Movie_Detail($detailMovieId: Int!) {
    movie_detail(id: $detailMovieId) {
      id,
      key,
    	name,
      description,
      genres,
      image
    }
}
```
## Then use these as example variables in playground
```
{
  "searchName": "the",
  "searchGenre": "drama",
  "detailMovieId": 17,
  "newMovie": {
    "id": 0,
    "key": "duplicating-newmovie",
    "name": "New Duplication Movie",
    "description": "A movie that keeps on duplicating endlessly.",
    "genres": [
        "horror",
        "comedy",
        "drama"
    ],
    "rate": "1.0",
    "length": "1hr 1mins",
    "image": "duplicate-new.jpg"
  },
  "updateMovie": {
    "id": 17,
    "key": "running-away",
    "name": "Running Away",
    "description": "Changed from running scared to running away.",
    "genres": [
        "action",
        "crime",
        "drama"
    ],
    "rate": "7.4",
    "length": "2hr 2mins",
    "image": "running-away.jpg"
  }
}
```
# Detailed walkthrough of movie creation, duplicate, update and listing

![image](https://github.com/nigelliudy/OleansMovies/assets/166240092/5d32f0f2-3383-49c0-a4b8-2630636c1851)

The objective is to add a movie titled "New Duplication Movie", attempt to add the same movie again, update a another movie, and list all movies.
1. Click on the play button and choose Create_Movie. This will add "New Duplication Movie" from the variable "newMovie".
2. Do the same again.
3. Now choose Movies_List and you should see the following in the results.
![image](https://github.com/nigelliudy/OleansMovies/assets/166240092/c9b24876-85b7-492a-8205-81324de790c5)

Notice how the "New Duplication Movie" can be added twice without the same id. To remove "home" and see the id in "movies_list":
1. Replace ```query Movies_List``` with the following
```
query Movies_List {
    movies_list(type: "list") {
      id,
      name
    }
}
```


