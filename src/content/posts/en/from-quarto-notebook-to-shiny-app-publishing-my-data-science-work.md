---
title: 'From Quarto Notebook to Shiny App: Publishing My Data Science Work'
description: 'A hands-on note for my future self about building static and interactive Quarto examples in Positron, then publishing them with Shiny Server OSS, Docker, and Coolify.'
pubDate: 2026-12-15
draft: false
heroImage: '/images/2026/12/shiny-quarto-coolify-cover.png'
heroImageAlt: 'Quarto and Shiny workflow from Positron through Shiny Server OSS, Coolify, and Hetzner to a browser-based data science dashboard'
categories: ['Data Science', 'Self-Hosting']
tags: ['Quarto', 'Shiny', 'Positron', 'Docker', 'Coolify']
toc: true
mermaid: true
---

This post is a note for my future self.

I recently made the move from VS Code to Positron. VS Code is a capable general-purpose editor; Positron feels like a better fit for my data science work because it is designed for that workflow, with first-class support for both Python and R, notebooks, Quarto, and interactive data exploration.[13][14]

After I started working in Positron, I discovered Quarto and Shiny apps. I was surprised by how easily I could take notebook-style analysis and turn it into a polished report or a web app someone else could use. That combination is what prompted this little self-hosting project.

I wanted a simple way to take work from a notebook or a small data app and make it available in a browser, on a server I control. I also wanted to understand the difference between a rendered report and an application that keeps running code after someone opens it.

That is useful for my master's degree in Data Science at CUCEA, University of Guadalajara. Many of our assignments start in notebooks, and some are easier to explain as small web apps. Being able to move from analysis to something a classmate can open in a browser will come in handy.

## What Shiny is

Shiny is an open-source framework from Posit for building interactive web applications around data and analysis. A Shiny app has a user interface, inputs such as sliders or dropdowns, and server logic that reacts to those inputs and updates outputs such as plots, tables, or text.[8]

Shiny is available for both R and Python. That means I can use the same general app-building idea with either language, but it does not mean one app's code runs unchanged in both. The R and Python implementations have their own packages, APIs, and runtime dependencies.[8][3][12]

The part that made the slider example click for me is reactivity: when the user changes an input, Shiny knows which calculations and outputs depend on it and updates the relevant output.[8]

```ashtml
<figure class="not-prose my-8 rounded-2xl border border-base-content/10 bg-base-200/50 p-4 shadow-sm">
  <pre class="mermaid">
flowchart LR
    U[User changes a control] --> I[Input value changes]
    I --> R[Reactive calculation in R or Python]
    R --> O[Plot, table, or text updates]
    O --> B[Browser displays the result]
  </pre>
  <figcaption class="mt-3 text-center text-sm italic text-base-content/60">
    Shiny reacts to an input change, updates the dependent output, and displays the result in the browser.
  </figcaption>
</figure>
```

## How Shiny compares with similar tools

Shiny is an application framework with R and Python implementations, while Dash uses Python callbacks.[8][11]

Streamlit makes it quick to turn a Python script into an app; Marimo starts with a reactive Python notebook that can also be deployed as an app.[9][10]

| Tool      | Language    | A useful way to think about it                                                                                             |
| --------- | ----------- | -------------------------------------------------------------------------------------------------------------------------- |
| Shiny     | R or Python | A reactive data-app framework. The R and Python implementations are separate, but both use inputs and reactive outputs.[8] |
| Marimo    | Python      | A notebook first: cells react to dependencies, and a notebook can also run as a script or deploy as a read-only app.[9]    |
| Streamlit | Python      | A quick path from a Python script to a web app. Widget changes cause the script to rerun.[10]                              |
| Dash      | Python      | A component-based app framework where callback functions connect inputs to outputs.[11]                                    |

For my current work, Shiny stood out because I can use R for a structured app and also explore a Python version later. Marimo is attractive when I want the notebook itself to be the main artifact. Streamlit is appealing for a quick Python app, while Dash gives me explicit callback wiring. The best fit depends on whether I am starting from an analysis notebook or designing an app for other people to use.

## The short version

Quarto is the authoring and rendering tool. It can start with a `.qmd` document or a Jupyter `.ipynb` notebook. The thing I publish depends on how I build it:

- A static document becomes HTML and supporting files. Its code runs when I render it.
- An interactive document using Shiny becomes a web application. The browser talks to a Shiny process that runs on the server.

Both can look interactive in a browser, but they are not the same kind of interactivity. A Plotly chart that responds in JavaScript can work in a static page; a Shiny input that causes R or Python code to run needs a server process.[1][2]

## What I built

I used Positron to create two small examples with dummy sales data:

1. `quarto-static-example.qmd`, a report with a table and plot.
2. `quarto-shiny-interactive-example.qmd`, a Shiny for R document with a slider that changes the plot.

The first document renders as HTML. The second declares `server: shiny` and separates its UI from its reactive server code. Quarto's Shiny for R format uses that metadata to run the document as an application.[3]

I hosted both examples with Shiny Server Open Source on my Hetzner server. Coolify manages the Docker Compose service and routes `https://shiny.cfocoder.com` to the container's internal port `3838`.

The simplified flow is:

```ashtml
<figure class="not-prose my-8 rounded-2xl border border-base-content/10 bg-base-200/50 p-4 shadow-sm">
  <pre class="mermaid">
flowchart LR
    S[Positron source: .qmd or .ipynb] --> Q[Quarto preview or render]
    Q -->|static| H[HTML and assets]
    Q -->|interactive R| R[Prerendered Quarto Shiny app]
    H --> SS[Shiny Server OSS]
    R --> SS
    SS --> C[Coolify proxy with HTTPS on shiny.cfocoder.com]
    C --> B[Browser]
  </pre>
  <figcaption class="mt-3 text-center text-sm italic text-base-content/60">
    Both static output and the interactive R app are served through Shiny Server OSS behind Coolify.
  </figcaption>
</figure>
```

## Static HTML: render once, serve many times

For the static example, I previewed and rendered the `.qmd`. Quarto produced an HTML file and a resource folder with the CSS, JavaScript, and plot image. Shiny Server can serve that output just like other static website files.[1]

The published directory looks like this:

```text
apps/
└── quarto-static/
    ├── quarto-static-example.html
    └── quarto-static-example_files/
        ├── figure-html/
        └── libs/
```

The page is available at:

<https://shiny.cfocoder.com/quarto-static/quarto-static-example.html>

The important detail is that the code ran before publication. Opening the HTML does not rerun R on the server. Browser-side widgets can still respond, but they use the data and code already shipped to the browser.

### A small gotcha: keep the static source out of the app folder

I initially copied the source `.qmd` into the same folder as the static HTML. Shiny Server treats `.qmd` files as Quarto/Shiny documents, so it tried to handle the source as an application instead of just serving the rendered page. The fix was simple: publish the HTML and its assets, and keep the static `.qmd` source outside the served app directory.

For this project, I kept that source under:

```text
/mnt/ducklake/Shiny_Server_Open_Source/quarto-sources/
```

## Interactive Quarto: keep the rendered bundle together

For the interactive R example, I used Positron's Preview, which ran `quarto serve` and generated the prerendered output. Shiny Server's `.qmd` support expects the source, generated HTML, and resource folder together; deploying only the raw `.qmd` is not enough.[4]

The deployed bundle is:

```text
apps/
└── quarto-interactive/
    ├── quarto-shiny-interactive-example.qmd
    ├── quarto-shiny-interactive-example.html
    └── quarto-shiny-interactive-example_files/
        └── libs/
```

The app URL is:

<https://shiny.cfocoder.com/quarto-interactive/quarto-shiny-interactive-example.qmd>

When a visitor moves the slider, Shiny sends the input to an R process and returns an updated plot. That server-side execution is the difference from the static report.

## How the server is put together

The Shiny Server service runs in Docker. The relevant image is pinned in the Compose file:

```yaml
image: ${SHINY_IMAGE:-rocker/shiny:4.4.3}
```

I chose a specific version rather than `latest` so a routine redeploy would not unexpectedly change the R environment. Rocker's `shiny` image includes Shiny Server and R; its versioned tags are intended to give a more stable environment.[5]

The app directory and logs live on the Hetzner host under `/mnt/ducklake/Shiny_Server_Open_Source/` and are bind-mounted into the container. That means recreating the container does not erase the apps. One caveat: on this server, `/mnt/ducklake` is a directory on the root filesystem, not a separate disk. It protects against removing the container, not against losing or reinstalling the host disk. Important data still needs an external backup.

Coolify sends HTTPS traffic to the Shiny Server service on port `3838`. I did not publish that port directly to the internet. Coolify's proxy handles the public domain and TLS certificate. Shiny itself needs WebSocket support through the proxy.

## What about Jupyter notebooks?

Quarto can render `.ipynb` files as HTML, so the static workflow also applies to notebooks. The source format does not determine the deployment type; what matters is whether the final output is static or needs a running Shiny process.[2]

A Quarto notebook with Shiny for Python is a different case. Quarto can generate an `app.py` application along with the HTML and assets, and Shiny Server can host Python apps when configured with a suitable Python runtime and dependencies.[1][7] My current image is set up for R, not Python, so it cannot run that Python app as-is. The image and configuration would need to be extended before trying it.

## Updating the container deliberately

I left the image pinned to `rocker/shiny:4.4.3`. If I later decide to update it, I should review the release changes, back up important app data, pull the new image in Coolify, and verify the service and apps afterward. With Coolify, a normal restart does not necessarily pull a newer image; the explicit **Pull latest and restart** action does.[6]

That is a useful distinction: updating the container image and publishing new app files are separate operations. The rendered app files sit in the host bind mount, so adding or replacing app content does not require rebuilding the Compose service.

## What I learned

- A `.qmd` or `.ipynb` is a source document, not automatically a running web app.
- Static HTML and a Shiny app can both look interactive, but only the Shiny version runs server-side code in response to user input.
- For static Quarto output, publish the HTML and its generated assets. Keep the source `.qmd` outside the Shiny Server app directory.
- For a prerendered Quarto document with Shiny for R, keep the `.qmd`, `.html`, and matching `*_files` directory together.[4]
- Coolify routes the domain to the container; the app files themselves live in the host's persistent bind mount.
- A pinned Docker image makes updates intentional. `latest` can move the R version as well as other image components.[5]
- A successful local Preview is not the final deployment. The real check is opening the URL and using the controls in a browser.

The most satisfying part was seeing the same small sales example in two forms: one as a report I can read, and one as a Shiny app I can interact with. That workflow gives me a practical bridge from coursework notebooks to web apps without starting with a large platform.

## Sources

[1] [Quarto dashboard deployment](https://quarto.org/docs/dashboards/deployment.html)
[2] [Using Python and Jupyter notebooks with Quarto](https://quarto.org/docs/computations/python)
[3] [Dashboards with Shiny for R](https://quarto.org/docs/dashboards/interactivity/shiny-r.html)
[4] [Shiny Server support for prerendered Quarto documents](https://github.com/rstudio/shiny-server/pull/531)
[5] [Rocker `shiny` image documentation](https://rocker-project.org/images/versioned/shiny.html)
[6] [Coolify: updating a service](https://coolify.io/docs/services/operations/update-service)
[7] [Self-hosted Shiny for Python deployments](https://shiny.posit.co/py/get-started/deploy-on-prem.html)
[8] [Shiny from Posit: R and Python](https://shiny.posit.co/)
[9] [marimo documentation](https://docs.marimo.io/)
[10] [Streamlit's basic concepts and data flow](https://docs.streamlit.io/get-started/fundamentals/main-concepts)
[11] [Plotly Dash callbacks](https://dash.plotly.com/basic-callbacks)
[12] [Quarto interactive Shiny for Python documents](https://quarto.org/docs/dashboards/interactivity/shiny-python/running.html)
[13] [About Positron](https://positron.posit.co/about.html)
[14] [Positron features](https://positron.posit.co/features.html)
