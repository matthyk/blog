---
title: "The Old REST Naming Debate Has a New Audience"
description: "A remark from Mike Amundsen at apidays Paris made me reconsider what API paths should tell AI agents."
date: "Dec 28 2026"
---

At apidays Paris 2026, I attended Mike Amundsen’s talk *Making Your APIs AI-Ready*. He spoke about how to design APIs that AI agents can discover and use. As a REST nerd, I kept thinking about one remark he made. In what feels like a throwaway sentence, he suggested using the URL to say what the operation does. In a blogging API, `POST /blog-post` would become `POST /createBlogPost`. It made me see a long-running debate differently.

### The debate about RESTful URLs

Ever since I started working with APIs, I’ve heard people debate whether RESTful URLs should contain verbs or nouns. If they contain nouns, should we use the singular or the plural? Those questions could get surprisingly heated. Over time, plural nouns seem to have become the accepted choice for RESTful URLs.

I’ve never found that debate particularly useful. A team can and should definitely agree on a naming convention for its own API. REST, however, leaves the choice of URL paths to the API designer. You could build a fully REST-compliant API with paths made of random letters, such as `/qzrmvk`. A client can discover that path in a form that also tells it how to call the operation. The client can **and should** use media types and link relations to guide its actions without interpreting the letters in the path (See [Roy Fielding on hypertext-driven REST APIs](https://roy.gbiv.com/untangled/2008/rest-apis-must-be-hypertext-driven)).

### We have a new audience

AI agents could take full advantage of such hypermedia-driven REST APIs. In practice, these APIs have never become mainstream. When we talk about REST APIs today, we usually mean HTTP APIs that use JSON-based payloads and are often tightly coupled to their clients. We now need to make these APIs, both existing and new, usable by autonomous AI agents. An API’s URLs will be among the first things an agent sees. The URL **could** be a good place to provide information about an operation. If that turns out to be true, and it helps agents use the API more effectively, I see two reasons to follow Amundsen’s suggestion.

1. It gives us a practical way to settle the naming debate. If the operation creates a blog post, `/createBlogPost` says so in plain language. We can use the design review to decide which fields the client needs to send and what response it can expect. The HTTP method still matters. A `POST /createBlogPost` request can create a blog post. Using `GET /createBlogPost` to do the same violates HTTP semantics and will cause problems.
2. AI agents give us reason to rethink, in general, the conventions we've been following for years. When an agent scans an API description for a way to create a blog post, `/createBlogPost` gives it another clue. I’d like to see how much that clue helps.

APIs are becoming more important because they let agents interact with the systems out there. That may make good API design more important than ever. But we also need to reconsider which patterns and conventions help us design APIs for agents and which make that work harder.
