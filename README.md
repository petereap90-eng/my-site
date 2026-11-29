# My site

My personal homepage, live at https://petereap.com. It's a small static site with no build step: plain HTML, one stylesheet and two JSON files.

## Pages

- `index.html`: the home page, with what I'm currently reading
- `books.html`: books I've read, loaded from `books.json`
- `movies.html`: films I've watched, loaded from `movies.json`
- `style.css`: the styles for every page

Page titles and nav links are kept lowercase ("books read", "films watched").

## How the lists are ordered

Both lists show on the site in alphabetical order by title. The pages sort them when they load, so the entries in `movies.json` and `books.json` don't need to be in any order. Add new ones wherever you like.

A leading "The", "A" or "An" is ignored when sorting, so "The Odyssey" is filed under O and "A Promised Land" under P.

## Add a film

Open `movies.json`, add an entry, save. Use a comma between entries.

    {
      "title": "Film Title",
      "year": 2024
    }

`year` is the year the film came out.

## Add a book

Open `books.json`, add an entry, save. Use a comma between entries.

    {
      "title": "Book Title",
      "author": "Author Name",
      "year": 2020
    }

`year` is the year the book came out. The list started from a Goodreads export.

## Change what I'm currently reading

Edit the list under "what i'm currently reading" in `index.html`. Each book is one `<li>` line.

## Preview locally

    python3 -m http.server

Then open http://localhost:8000. Opening the HTML files directly won't work, because the pages load their data with fetch.

## Publishing

The site is hosted with Cloudflare Pages, which deploys the `main` branch of this repo. Anything pushed to `main` goes live on petereap.com, so preview first.
