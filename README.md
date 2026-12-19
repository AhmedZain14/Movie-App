# Movie App

A movie browsing page that pulls live data from The Movie Database (TMDB) API. Built with HTML, CSS and vanilla JavaScript on top of Bootstrap 5.

**Live demo:** https://ahmedzain14.github.io/Movie-App/

## What's in it

- Loads trending movies for the day on page load
- Slide-out sidebar to switch between Now Playing, Popular, Top Rated and Upcoming
- Search box that queries TMDB by movie title as you type
- Movie cards with poster, title, short overview, rating and release date
- Small reveal-on-scroll animation for the cards
- Contact form with client-side validation (name, email, phone, age, password) using regular expressions

## Built with

HTML5, CSS3, vanilla JavaScript (ES5 style), Bootstrap 5, Font Awesome, TMDB API

## Run it locally

Clone the repo and open `index.html`. Because the page fetches from the TMDB API, open it through a local server rather than double-clicking the file:

```
git clone https://github.com/AhmedZain14/Movie-App.git
cd Movie-App
python -m http.server
```

The TMDB API key used by the demo is set in `js/main.js`; for your own copy, replace it with your own key from themoviedb.org.
