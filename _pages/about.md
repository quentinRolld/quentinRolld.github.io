---
layout: about
title: about
permalink: /
subtitle: <a href='#'>PhD candidate - CEA List - INRIA Nancy</a>

roles:
  - PhD candidate
  - Intelligent Robotics
  - Computer Vision
  - Imitation Learning
  - Reinforcement Learning
  - Anomaly Detection

profile:
  align: right
  image: prof_pic_4.jpg
  image_circular: true # crops the image to make it circular
  more_info: >
    <p>Centre CEA Nano-INNOV</p>
    <p>2 Boulevard Thomas Gobert</p>
    <p>91120 Palaiseau, FRANCE</p>

selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<!-- Write your biography here. Tell the world about yourself. Link to your favorite [subreddit](http://reddit.com). You can put a picture in, too. The code is already in, just name your picture `prof_pic.jpg` and put it in the `img/` folder.

Put your address / P.O. box / other info right below your picture. You can also disable any of these elements by editing `profile` property of the YAML header of your `_pages/about.md`. Edit `_bibliography/papers.bib` and Jekyll will render your [publications page](/al-folio/publications/) automatically.

Link to your social media connections, too. This theme is set up to use [Font Awesome icons](https://fontawesome.com/) and [Academicons](https://jpswalsh.github.io/academicons/), like the ones below. Add your Facebook, Twitter, LinkedIn, Google Scholar, or just disable all of them.
-->

I am a French PhD candidate at CEA List Saclay, in collaboration with INRIA Nancy. My research is situated at the intersection of robotics, deep learning, and computer vision. My thesis investigates imitation learning for robotics, with a particular emphasis on improving existing imitation learning policies by leveraging one-class anomaly detection techniques.

[Linkedin](https://linkedin.com/in/quentinrolland) - 
[Github](https://github.com/quentinRolld) - 
[X](https://x.com/quentin_rollnd) -
[LetterBox](https://boxd.it/ccQ01)

My research in a nutshell:
My goal is to quantify the quality of a robotic system's states (at a very high level of definition with multimodal data), to make robot imitation learning safer and more adaptive. Building on FIDeL and Robot-WATCHDOG, two real-time failure detectors trained exclusively on successful demonstrations, we explore how to distinguish actual task failures from harmless deviations. My research focuses on two complementary directions: using detected failures to trigger timely human interventions during robot execution, and leveraging failure signals to guide policy fine-tuning through a learned, action-conditioned failure critic. To do that, we combine interactive imitation learning, adaptive calibration, and human corrective feedback. The overall goal is to reduce the need for human supervision while enabling robots to improve beyond their initial demonstrations.