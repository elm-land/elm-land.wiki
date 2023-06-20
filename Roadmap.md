## Introduction 👋 

[Elm Land](https://elm.land) is all about building production-ready web applications. For that reason, this roadmap is focused on adding features that make building real production web apps easy! As mentioned in [our "Hello, world!" post](https://elm.land/news/hello-world), we'll know Elm Land is ready for v1.0 when we can use it to __create GitHub from scratch__. 

GitHub is a great app to build, because it can answer the common questions modern frontend developers have:

- How do I organize a big project?
- How can I talk to a real backend API?
- How do I work with OAuth user authentication?
- How do I create a design system? (including responsive design & dark mode)
- How do I reuse UI and layouts? (everything from simple labels to highly stateful components)

The Elm Land project is deeply inspired by Evan Czaplicki's notion of ["Usage-driven design"](https://youtu.be/oYk8CKH7OhE?t=2130), so we're hoping to design the framework's feature set and tooling around the real-world problems we find in practice.

By starting with a GitHub clone, we can uncover real pain points in the framework early-on. On top of that, when we are able to announce Elm Land v1.0, we'll have an awesome and fully-featured web app to share!

## The Road to v1.0 🛣

__This roadmap is subject to change__, but here's what we've discovered so far:

### Making applications

The core `elm-land` command-line tool (available on NPM) is designed to make creating, scaling, and working with applications easy.

- [x] Creating new projects (`elm-land init <project-name>`)
- [x] Adding new pages and routes (`elm-land add page <url>`) 
- [x] Creating reusable layouts (`elm-land add layout <ModuleName>`)
- [x] Supporting Elm UI, Elm CSS, and custom view libraries (`elm-land customize view`)
- [x] Sharing application state across pages (`elm-land customize shared`)
- [x] Defining custom side-effects (`elm-land customize effect`)
- [x] Providing built-in helpers for authentication (`elm-land customize auth`) 
- [x] Allow folks to see all routes in their app (`elm-land routes`)
- [x] Add support for catch-all routes (`/blog/*`)
- [x] Elm-quality error messages for Elm Land errors (User should _never_ see an Elm error in a generated file)
- [x] Explore TypeScript interop as the default

### Sharing guides & resources

The official Elm Land website ([elm.land](https://elm.land)) is a resource to help folks see concrete examples of how to build web applications using the framework.

- [x] Hello, world!
- [x] Pages, layouts, and CSS
- [x] User input
- [x] JSON and REST APIs
- [x] User authentication
- [x] URLs and query parameters
- [x] Interop with JavaScript
- [x] Handling errors in production
- [ ] Working with GraphQL APIs
- [ ] Building a design system
- [x] Deploying to production
- [ ] Upgrading from [elm-spa](https://elm-spa.dev)

### Providing a plugin ecosystem

The core Elm Land CLI is very minimal, and works with existing Elm community tools. In order to create a cohesive experience, Elm Land will also come with a few first-class plugins for common web application needs.

Although these plugins are designed to work with Elm Land, they are __also__ being designed to be used in _any_ Elm project. That means if you have an Elm application today, and still want to use a plugin– you can!

- [ ] Generate Elm code from GraphQL ([`elm-land graphql`](https://github.com/elm-land/elm-land/tree/main/projects/graphql))
- [ ] Generate a custom Design System from colors, spacing, etc ([`elm-land ui`](https://github.com/elm-land/elm-land/tree/main/projects/ui))

## Community-driven features 🌈 

Members of the [Elm Land Discord](https://join.elm.land) have made some suggestions based on challenges they've encountered in practice. Not every problem should be solved at the framework-level, but here are some upcoming features driven by folks in the community:

- [x] Allowing external redirects during user authentication
- [x] Supporting hash-based URL routing

Come join the community and share suggestions, report bugs, and show off your latest Elm Land project!

https://join.elm.land


