# 🌈 Elm Land
> Reliable web apps for everyone.

### Table of contents

- [Overview](#overview)
- [Projects](#projects)
  - [`elm-land`](#-elm-land-1)
  - [`@elm-land/graphql`](#-elm-landgraphql)
  - [`@elm-land/ui`](#-elm-landui)
- [Roadmap](#roadmap)
- [Contributing](#contributing)

## Overview

The [Elm Land](https://elm.land) project is designed to make building production-ready [Elm](https://elm-lang.org) applications easy for folks coming from the broader web development space. It takes inspiration from wonderful projects like [React's Next.js](https://nextjs.org), [Vue's Nuxt.js](https://nuxtjs.org), and [Svelte's Sapper](https://sapper.svelte.dev/).

Choosing Elm as a foundation gives developers many benefits:
- [Immensely helpful error messages](https://elm-lang.org/news/compiler-errors-for-humans)
- [No runtime errors in practice](https://guide.elm-lang.org/error_handling)
- [Small asset sizes](https://elm-lang.org/news/small-assets-without-the-headache)
- [Near-instant compilation times](https://elm-lang.org/news/small-assets-without-the-headache#compile-times)

As a beginner, how can you get those benefits? The web frameworks mentioned above do an __incredible__ job of providing concrete examples for how to build real web applications in their ecosystem. Elm Land's goal is to help answer the common questions you'll run into when getting started with a new technology. Here's how Elm Land is going to achieve that goal:

1. Create [step-by-step, beginner-friendly guides](https://elm.land/guide) for common web app features
1. Provide a single [`elm-land` command-line tool](https://npmjs.org/elm-land) for building apps
1. Design a cohesive ecosystem of [Elm Land projects](#projects), designed to work together.

## Projects

The Elm Land monorepo contains many projects that address different problems in the web development space. Here is a breakdown 

### 🌈 elm-land

Building a wonderful web app in Elm is 100% possible– but there are a lot of choices you have to make along the way. The `elm-land` project provides tooling and an opinionated way to organize your application, and you'll get the benefits of building things in a standard way. Following Elm Land's conventions enables you to leverage years of combined experience. If you need help, the community can provide consistent answers– because we all run into similar challenges when building real things!

Here are just a few questions that the `elm-land` project is designed to help answer:

- "How do I create a new project?"
- "How do I organize my application?"
- "How do I reuse UI and layouts?"
- "How do I add new pages and routes?"
- "How do I share information from one page to another?"

[Learn more here](./projects/elm-land)

### 🔄 @elm-land/graphql

__Motivation__

Because Elm has an emphasis on building reliable web apps, it works with JSON in a unique way. If you've used an REST API, you know that the JSON you actually receive from an API might not match what your application expected! Elm uses something called "JSON decoders" to handle these kinds of problems right away, so they don't lead to unexpected bugs later on in your UI.

If you are new to Elm (like I was) initially learning how to write your own JSON decoders can be intimatidating. Luckily, this common hurdle can be avoided entirely if your backend is using GraphQL!

When working with a GraphQL API, the backend _always_ provides a GraphQL schema that perfectly describes what kind of JSON will be returned. Rather than writing those JSON decoders by hand, we can have a tool that reliably generates that JSON code for you from a standard `.graphql` file!

[Learn more here](./projects/elm-landgraphql)

### 🎨 @elm-land/ui

[Elm UI](https://github.com/mdgriffith/elm-ui) completely changed the way that I build CSS layouts. [TailwindCSS](https://tailwindcss.com/) changed the way folks can scale their design systems. By combining these two projects into one package, we'll be able to leverage:

- Easy refactoring when adding/removing design system tokens
- Clear, readable class names in the browser
- One place to define your design system

[Learn more here](./projects/elm-landui)

## Roadmap

Today, the Elm Land project is published on NPM under an early-access `v0.x` alpha release. 

How do we know when it's `v1.0.0` ready? When we can show examples of how to build real applications:
- [x] Publish website at [elm.land](https://elm.land)
- [x] Add guide for "Hello world"
- [x] Add guide for "Pages and layouts"
- [x] Add guide for "User input"
- [x] Add guide for "Working with REST APIs"
- [ ] Add guide for "Working with GraphQL APIs"
- [ ] Add guide for "Building a design system"
- [ ] Add docs for "Upgrading from elm-spa"
- [ ] Add docs for "Using Elm UI or Elm CSS"
- [ ] Add docs for "Working with side-effects"
- [ ] Add docs for "Accessing environment variables"
- [ ] Add docs for "Interop with JS" (TS support is also being explored!)

## Contributing

Elm Land is run a bit differently than some open-source projects. Rather than submitting issues and pull requests, everything with Elm Land  starts with a conversation!

If you'd like to contribute to the codebase, fix issues with the guide, report weird bugs, or suggest cool features– join the [official Elm Land Discord here](https://discord.gg/vnmYFfySbH).

Be sure to say hey, and tell us about yourself! We're excited to have you!
