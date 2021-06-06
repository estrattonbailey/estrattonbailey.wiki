Presta is a serverless-first web framework. You define lambda-like handlers and routes, and it handles file watching and serves your pages and endpoints. You bring your own templating, CSS pipeline, and frontend runtime (if you even need one), and Presta stays out of the way.

It's small size and simplicity means it can fit into tight spaces. You can use it to build entire sites, or only portions of them. You can build APIs, generate static files, or RSS feeds. You can even run multiple Presta instances easily within a single directory structure. It's entirely up to you.

One of Presta's main goals is to be boring. That's what makes it fun to build with it.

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

## Why another framework

If the web is built with layers, then the thinner our layer is the easier it is to see the one beneath. Where did we come from, where are we going, how much will a beer cost when we get there. Most "modern" ways to build websites have become gardens with higher and higher walls. Escaping them is hard, and there aren't many options out there that allow us to mix and match schools of thought.

These thick layers obscure [where we came from and where we're at now](https://macwright.com/2020/05/10/spa-fatigue.html). And that's probably both good and bad.

Good because it [makes it hard to fail](https://blog.codinghorror.com/falling-into-the-pit-of-success/), but bad because what's good for devs [isn't always good for end users.](https://www.pingdom.com/blog/webpages-are-getting-larger-every-year-and-heres-why-it-matters/)

I think we need to get back to "simple by default" and "fast by default". We should embrace new patterns that make our lives easier, without setting up new barriers that keep out other devs and other end users. Sprinkle of new, with healthy helping of old.

> The foundations are now sufficiently complicated enough on their own that it seems foolish to go add more optional complexity on top of it - [Frank Chimero](https://frankchimero.com/blog/2018/everything-easy/)

The web is a series of [collapsed layers](https://www.swyx.io/collapsing-layers/) (fascinating article btw). What we build today is just another layer of sediment. Eventually, layers settle, and what we end up with is [far enough from where we started](https://macwright.com/2020/05/10/spa-fatigue.html) that it's difficult to see the creaks and cracks between them.

And maybe that's good in some ways. Many libraries and frameworks today have increased developer productivity by a huge margin and are spawning an entire generation of new developers. But what's good for us as devs is often not great for our end users. What's considered modern and fast often comes out looking more like complex to maintain and slow to load for end users. Clean abstractions can quickly become cumbersome when trying to push the envelope or eject some of the more convention-heavy options.

There are a lot of frameworks and surrounding communities doing a great job of pushing for a more hybrid approach to sites. Vue, and maybe even more so Svelte, are leading the charge here


Mix and match frameworks within a Presta site. We aren't going to manage that complexity though, you gotta string it together yourself.


