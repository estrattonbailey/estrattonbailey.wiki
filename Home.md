Presta is a serverless-first web framework. You define lambda-like handlers and routes, and it handles file watching and serves your pages and endpoints. It's really quite boring — you bring your own templating, CSS pipeline, and frontend runtime (if you even need one), and Presta stays out of the way.

It's small size and simplicity means it can fit into tight spaces. You can use it to build entire sites, or only portions of them. Or build APIs, generate static files and RSS feeds. You can even run multiple Presta instances easily within a single directory structure. It's entirely up to you.

And, you can get started right now from your command line. Create a file, then run `presta watch`.

```javascript
// index.js
export const route = '*'
export async function handler () {
  return '<h1>Hello world!</h1>'
}
```

```bash
npx presta watch index.js
```



