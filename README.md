# My Blog with a Database

This is a small blog website I built while learning back-end development with Node.js. Before this, my pages were only static HTML, so the main thing I wanted to learn here was how to save data in a database and show it again later.

The app uses Express for the server, EJS for the pages, and MongoDB with Mongoose for storing the posts. On the home page you see all the blog posts. There is a compose page where I can write a new post with a title and content, and when I publish it, the post is saved in MongoDB. Clicking a post title opens that post on its own page. There are also simple About and Contact pages.

Connecting Express to MongoDB and getting the routes right took me some tries, especially the post page where the post id comes from the URL. The design is simple, but the important part for me was that the posts stay saved after restarting the server, which was not possible with my earlier projects.

## How to run it

You need Node.js and MongoDB running on your computer. The app connects to a local database called `blogDB`.

```
npm install express ejs mongoose lodash body-parser
node app.js
```

Then open http://localhost:3000 in your browser. There is no login or admin area yet, so anybody who can open the compose page can publish a post. That is fine for learning, but I would not deploy it like this.

Fuad Tafese — github.com/fuad-tafese-dev
