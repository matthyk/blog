---
title: "The Old REST Naming Debate Has a New Audience"
description: "A remark from Mike Amundsen at apidays Paris made me reconsider what API paths should tell AI agents."
date: "Dec 28 2026"
---

At apidays Paris 2026, I attended Mike Amundsen’s talk *Making Your APIs AI-Ready*. He spoke about how to design APIs that AI agents can discover and use. I kept thinking about one brief comment from the talk. In what feels like a throwaway sentence, he suggested using the URL to say what the operation does. In a blogging API, `POST /blog-post` would become `POST /createBlogPost`. For me, as a REST nerd, that sentence really made an impression on me. And it gave me a new perspective on an old but still ongoing debate. 

### The (old) and ongoing discussion about RESTful URLs

Since I am dealing with (REST) APIs, there was this discussion, if the URLs of a RESTful API should include verbs or nouns. If they contain nouns, should we use the singular or the plural? And those questions could get surprisingly heated. It feels like, that, step by step, a winner has emerged from this debate, and nouns in the plural are meant to be conform to REST.

I never found the debate useful at all. A team can agree on a naming convention for its own API. REST itself leaves the spelling of URL paths completly untouched. You could build a perfectly REST conform API whose paths are random strings of letters, such as `/qzrmvk`. A client can discover that path in a form that also tells it how to call this specific operation. The client can **AND SHOULD** act without having to interpret the letters and just be guided by media types and link relations (see https://roy.gbiv.com/untangled/2008/rest-apis-must-be-hypertext-driven). 

### We've got a new Audience

And while AI agents give us the capabilities to use the full potential of hypermedia-driven REST APIs, the realitiy is that such APIs have never become mainstream. When we talk about REST APIs nowadays, we mostly talk about HTTP and JSON-based API which are often highly coupled to their clients. And our task is now to make such APIs (existing and new ones) ready to be consumed from autonomous AI agents. And one of the first information and agents will get about and APIs will be its URLs. So it **could** be a good place to put information about the operation in it. Assuming that it really helps agents use the API more effectively, I like Mike Amundsen's suggestion for two reasons:

1. First, it gives us a practical way to settle the naming debate. If the operation creates a blog post, `/createBlogPost` says so in plain language. We can spend the design review on questions like which fields the client needs to send and what response it can expect. However, the semantics of HTTP still matters. `POST /createBlogPost` and `GET /createBlogPost` are semantically completly different things, and one is completly fine and the other is wrong, and can and will cause issues.
2. Second, AI agents give us a reason to revisit conventions we’ve used for years. When an agent scans an API description for a way to create a blog post, `/createBlogPost` gives it another clue. I’d like to see how much that clue helps.


APIs are getting more and more important, to provide agents the capability to interact with a wide variety of systems. And that is exactly why good API design is perhaps more important than ever. But in doing so, we also need to rethink existing patterns and conventions so that we don't get in our own way.
