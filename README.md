# Nostagalia
 
A simple trivia game created on the occasion of Reza's wedding for everyone to enjoy.

Play it at https://abid357.github.io/nostagalia/ (works on phones too).

## Running locally

Open `index.html` in a browser. Sharing the score card as an image only works
when the page is served over http(s), so for that run a local server:

```
python -m http.server 8765
```

## Deploying

The site is plain static files hosted on GitHub Pages, published from the
`main` branch. Pushing to `main` updates the live game within a minute or two.
