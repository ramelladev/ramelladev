---
date: '2026-12-08T13:07:27Z'
draft: false
title: 'Building a Blog - LSNT Day 1'
---
Welcome to day one of my blogging journey! As part of my tech career and personal growth journey, I've decided to start putting down my thoughts and sharing them with others. So what about the title; what is LSNT? *Learn Something New Today*. I live every day by my own personal mantra, "The day I stop learning is the day I stop living." There is always something new to learn, even if it seems small and insignificant at the time. We never know when today's curiosity will lead to tomorrow's "aha!" moment. So what did I learn today?

# What to do with all these thoughts

So, I needed a place to write and publish my own thoughts. I have my Obsidian Vault with all my journaling and notes. I use git and Github to sync my vault across all devices. I even have my own domain through Cloudflare, but what can bring this all together? Hugo!

Hugo is an open source project written in Go that is made to generate static web pages. Hugo supports many document formats, but it defaults to Markdown which is perfect for me since I'm already using Obsidian notes. But once the files are converted to HTML, where do I host it? I could host a small webserver on my cluster, but let's be honest; things happen. Internet goes down, my homes power can go out - any number of things. I want my post to be available any time someone finds me. As my domain is already managed through Cloudflare, I decided Cloudflare Workers and Pages would be my best choice. Let's get everything installed and put these pieces together.

# Git Init

Let's start with the git repository. I initialized my repository on GitHub as I prefer to use devcontainers. Because of this preference, the first file I setup was a .devcontainer.json. As a Mac user, I tend to install my command line tools with homebrew. Thankfully, the Homebrew project provides a development image I can use as a base for my devcontainer. I’ll install the tools I need in the postCreateCommand and port forward port 1313. This will be important for testing with `hugo server` later. Now I’m ready to build my site and test no matter where I am.

``` JSON
{
  "image": "ghcr.io/homebrew/brew:7.0.19",
  "remoteUser": "linuxbrew",
  "postCreateCommand": "/home/linuxbrew/.linuxbrew/bin/brew install vim tmux starship hugo -y >/dev/null 2>&1",
  "forwardPorts": [
    1313
  ]
}
```

# Building the site

Hugo has everything I need to build the site from this point. I’ve spun up a devcontainer and I’m sitting at /workspaces/ramelladev. I’ll use the commands below to initialize my Hugo site and install my theme of choice: [hugo-blog-awesome](https://github.com/hugo-sid/hugo-blog-awesome)

Creating the structure for the site is an easy one-liner:
`hugo new site <site name>`
I chose to call my first site here “blog” and added an additional flag, `--format yaml` (I prefer YAML over the default toml for my configurations). Next, I changed directories into the Hugo folder and setup my modules.

```
cd blog
hugo mod init github.com/<user>/<repo>
hugo mod get github.com/hugo-sid/hugo-blog-awesome/v2
```

At this point, I have my directory structure and I have a theme I want, but I need to tell hugo how to use this theme. This configuration is done in hugo.toml, or in my case, hugo.yaml. Below is the relevant code snippet to enable the theme and get us ready to build and test:

``` YAML
#hugo.yaml
baseURL: https://ramella.dev/
locale: en-us
title: Ramella's RAMblings
module:
  imports:
    path: github.com/hugo-sid/hugo-blog-awesome/v2
...
```

Now I was ready to build and test my site! There was a slight problem, though. My theme required a couple of additional dependencies to build successfully: the Sass compiler (`sass/sass/sass`) and the Go toolchain. After installing both through Homebrew, I was able to successfully build my blank blog with `hugo build`.

Once the site was done building, I ran `hugo server` and navigated to http://localhost:1313 to take a first look at my site.

# Hosting the site

For my hosting platform, I chose Cloudflare Workers & Pages. This gave me an easy to set up hosting platform at no additional cost. I set up my site through the Cloudflare Dashboard. Cloudflare has really good documentation on this process [here](https://developers.cloudflare.com/pages/framework-guides/deploy-a-hugo-site/#deploy-with-cloudflare-pages) which I followed to the letter. There were two important things I had to change due to my setup, though. I had to expand the Advanced Options on the "Create Application" page to set my project path to `/blog` where my site actually lives in my repo. I also had to set the `HUGO_VERSION` environment variable as Cloudflare Workers & Pages defaulted to an older version that was not compatible with my theme. I verified the build completed successfully, and I wired up my domain address to the site. Now, any changes to the main branch of my github repository will be reflected automatically going forward.

And that's a wrap on day one! I now have a place to share my projects, document what I'm learning, and hopefully connect with others along the way. There's plenty more I want to explore, and I'm sure I'll run into a few challenges along the way. But that's the fun of it. There's always something new to learn, and today I learned a little more about Hugo, Cloudflare, and building a publishing workflow of my own. Here's to the next one!
