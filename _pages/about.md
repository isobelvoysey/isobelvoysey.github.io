---
layout: about
title: about
permalink: /
subtitle: >-
  I study how children's lives and experiences are being shaped by AI and work with children, families, and experts to design and evaluate better technologies.

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Department of Computer Science</p>
    <p>University of Oxford</p>

selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts

_styles: |
  .about-header {
    display: flex;
    align-items: flex-start;
    gap: 2rem;
    text-align: left;
  }
  .about-profile {
    flex: 0 0 30%;
    width: 30%;
    max-width: 240px;
    margin: 0;
  }
  .about-identity {
    flex: 1;
    min-width: 0;
  }
  .about-identity .post-title {
    margin-top: 0;
  }
  .about-section {
    margin: 2.5rem 0;
  }
  .about-section-card {
    margin: 1rem 0;
    padding: 1.5rem;
    border: 1px solid var(--global-divider-color);
    border-radius: 0.75rem;
    background: var(--global-card-bg-color);
  }
  .about-section-card h3:first-child {
    margin-top: 0;
  }
  .about-section-heading {
    margin-bottom: 1.5rem;
  }
  .about-section-card .publications {
    margin-top: 1rem;
  }
  .relevant-publications-heading {
    margin: 1.5rem 0 0.75rem;
    font-size: 1rem;
    font-weight: 600;
  }
  .about-section-divider {
    margin: 2.5rem 0;
    border: 0;
    border-top: 1px solid var(--global-divider-color);
  }
  .about-painting-note {
    margin-top: 1.5rem;
    padding-top: 1rem;
    border-top: 1px solid var(--global-divider-color);
  }
  @media (max-width: 575.98px) {
    .about-header {
      flex-direction: column;
      gap: 1rem;
    }
    .about-profile {
      flex: none;
      width: min(100%, 12rem);
      max-width: 12rem;
    }
    .about-section-card {
      padding: 1rem;
    }
  }
---

<!-- Hi, I'm Isobel and I'm a postdoc working on the [CHAILD project](https://chaild.org) at the University of Oxford.

I'm interested in using technology for social good, particularly with children. I completed my PhD at the University of Edinburgh on child-robot interaction, designing and evaluating a zoomorphic robot for animal welfare education. My supervisors were [Michael Herrmann](https://www.research.ed.ac.uk/en/persons/michael-herrmann), [Lynne Baillie](https://www.edinburgh-robotics.org/academics/lynne-baillie), and [Joanne Williams](https://edwebprofiles.ed.ac.uk/profile/joanne-williams).

Alongside my research, I enjoy teaching undergrads about robotics and tech ethics, as well as participating in outreach activities to bring computer science and university-style learning to children and teenagers. Outside work, I like swimming, cooking, and cryptic crosswords. -->

<hr class="about-section-divider">

<h2 class="about-section-heading">Current research</h2>

<div class="about-section-card" markdown="1">

### Children's agency in interactions with AI

In the UKRI-funded [CHAILD project](http://chaild.org), we aim to define children's agency in the context of AI and seek ways to support children's agency, particularly in their interactions with commercially available chatbots.

<h4 class="relevant-publications-heading">Relevant publications</h4>
<div class="publications">
  {% bibliography --group_by none --query @*[homepage_group=theme_one]* --template bib_card %}
</div>
</div>

<div class="about-section-card" markdown="1">

### GenAI and parenting support

Parents are increasingly turning to genAI for advice and support in child-rearing. I investigate the characteristics of AI-generated advice and novel paradigms for genAI parenting support, focusing on relational aspects, such as parenting style and parent-child connection.
<!-- the parent -child relationship -->

<h4 class="relevant-publications-heading">Relevant publications</h4>
<div class="publications">
  {% bibliography --group_by none --query @*[homepage_group=theme_two]* --template bib_card %}
</div>
</div>

<hr class="about-section-divider">

<h2 class="about-section-heading">Earlier work</h2>

<div class="about-section-card" markdown="1">

### Robots for better child-animal relationships

During my PhD, I designed and evaluated a zoomorphic robot for animal welfare education.

<h4 class="relevant-publications-heading">Relevant publications</h4>
<div class="publications">
  {% bibliography --group_by none --query @*[homepage_group=theme_three]* --template bib_card %}
</div>
</div>

<hr class="about-section-divider">

<div class="about-me about-section" markdown="1">

<h2 class="about-section-heading">About me</h2>

I completed my PhD at the University of Edinburgh on child-robot interaction, designing and evaluating a zoomorphic robot for animal welfare education. My supervisors were [Michael Herrmann](https://www.research.ed.ac.uk/en/persons/michael-herrmann), [Lynne Baillie](https://www.edinburgh-robotics.org/academics/lynne-baillie), and [Joanne Williams](https://edwebprofiles.ed.ac.uk/profile/joanne-williams).

I use participatory methods to understand children and families' experiences with technology and how technology can be designed for better experiences. I'm an interdisciplinary researcher, working closely with colleagues in psychology, philosophy, and education.

Alongside my research, I enjoy teaching undergrads about robotics and tech ethics, as well as participating in outreach activities to bring computer science and university-style learning to children and teenagers. Outside work, I like swimming, cooking, and cryptic crosswords.

<p class="small text-muted about-painting-note"><em>The site's colour themes are drawn from two of my favourite paintings---see if you can guess which ones.</em></p>
</div>
