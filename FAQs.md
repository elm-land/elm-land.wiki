# 🙋‍♂️ Frequently asked questions

## Does Elm Land support SSR?

No, Elm Land does not support server-side rendering 

I always recommend [elm-pages](https://github.com/dillonkearns/elm-pages) to anyone who has SSR requirements, or the need to customize HTML meta tags for each page. Dillon added a lot of cool features to elm-pages that are not a part of the Elm Land framework. 

Elm Land is still in it's early phases, but it designed more for "web apps" than "websites". If you are making an app behind a user sign-in form that talks with an API, it might be a great fit for you!


## Will Elm Land expose Vite server options?

Maybe one day, but hopefully we don't need to! 

One of the design goals with Elm Land's server is to prevent users from needing to mess with dev server configuration. The JavaScript ecosystem moves really fast– and new dev servers come out every few months. [Vite](https://vitejs.org) is a promising technology, so the first version of `elm-land server` uses it under the hood!

You might share the experience of starting a project with Webpack, migrating to Parcel, then Snowpack, then Vite, Parcel 2, etc. When a new great frontend development server comes out, we want to be able to automatically upgrade the entire Elm Land community. 

The tradeoff here is not exposing low-level configuration options that are specific to any framework. One potential idea is to expose a `server` field in the `elm-land.json` file that allows users to specify proxies, ports, etc in a server-agnostic way– so there's no upgrade cost to get the latest "blazing fast" server in a few months.

