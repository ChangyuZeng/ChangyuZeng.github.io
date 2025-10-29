<!--
---
permalink: /
title: "Academic Pages is a ready-to-fork GitHub Pages template for academic personal websites"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

This is the front page of a website that is powered by the [Academic Pages template](https://github.com/academicpages/academicpages.github.io) and hosted on GitHub pages. [GitHub pages](https://pages.github.com) is a free service in which websites are built and hosted from code and data stored in a GitHub repository, automatically updating when a new commit is made to the repository. This template was forked from the [Minimal Mistakes Jekyll Theme](https://mmistakes.github.io/minimal-mistakes/) created by Michael Rose, and then extended to support the kinds of content that academics have: publications, talks, teaching, a portfolio, blog posts, and a dynamically-generated CV. Incidentally, these same features make it a great template for anyone that needs to show off a professional template!

 You can fork [this template](https://github.com/academicpages/academicpages.github.io) right now, modify the configuration and Markdown files, add your own PDFs and other content, and have your own site for free, with no ads!

A data-driven personal website
======
Like many other Jekyll-based GitHub Pages templates, Academic Pages makes you separate the website's content from its form. The content & metadata of your website are in structured Markdown files, while various other files constitute the theme, specifying how to transform that content & metadata into HTML pages. You keep these various Markdown (.md), YAML (.yml), HTML, and CSS files in a public GitHub repository. Each time you commit and push an update to the repository, the [GitHub pages](https://pages.github.com/) service creates static HTML pages based on these files, which are hosted on GitHub's servers free of charge.

Many of the features of dynamic content management systems (like Wordpress) can be achieved in this fashion, using a fraction of the computational resources and with far less vulnerability to hacking and DDoSing. You can also modify the theme to your heart's content without touching the content of your site. If you get to a point where you've broken something in Jekyll/HTML/CSS beyond repair, your Markdown files describing your talks, publications, etc. are safe. You can rollback the changes or even delete the repository and start over - just be sure to save the Markdown files! You can also write scripts that process the structured data on the site, such as [this one](https://github.com/academicpages/academicpages.github.io/blob/master/talkmap.ipynb) that analyzes metadata in pages about talks to display [a map of every location you've given a talk](https://academicpages.github.io/talkmap.html).

For those users that need more advanced functionality, the template also supports the following popular tools:
- [MathJax](https://www.mathjax.org/) for mathematical equations
- [Mermaid](https://mermaid.js.org/) for diagraming
- [Plotly](https://plotly.com/javascript/) for plotting

Getting started
======
1. Register a GitHub account if you don't have one and confirm your e-mail (required!)
1. Fork [this template](https://github.com/academicpages/academicpages.github.io) by clicking the "Use this template" button in the top right. 
1. Go to the repository's settings (rightmost item in the tabs that start with "Code", should be below "Unwatch"). Rename the repository "[your GitHub username].github.io", which will also be your website's URL.
1. Set site-wide configuration and create content & metadata (see below -- also see [this set of diffs](https://archive.is/3TPas) showing what files were changed to set up [an example site](https://getorg-testacct.github.io) for a user with the username "getorg-testacct")
1. Upload any files (like PDFs, .zip files, etc.) to the files/ directory. They will appear at https://[your GitHub username].github.io/files/example.pdf.  
1. Check status by going to the repository settings, in the "GitHub pages" section

Site-wide configuration
------
The main configuration file for the site is in the base directory in [_config.yml](https://github.com/academicpages/academicpages.github.io/blob/master/_config.yml), which defines the content in the sidebars and other site-wide features. You will need to replace the default variables with ones about yourself and your site's github repository. The configuration file for the top menu is in [_data/navigation.yml](https://github.com/academicpages/academicpages.github.io/blob/master/_data/navigation.yml). For example, if you don't have a portfolio or blog posts, you can remove those items from that navigation.yml file to remove them from the header. 

Create content & metadata
------
For site content, there is one Markdown file for each type of content, which are stored in directories like _publications, _talks, _posts, _teaching, or _pages. For example, each talk is a Markdown file in the [_talks directory](https://github.com/academicpages/academicpages.github.io/tree/master/_talks). At the top of each Markdown file is structured data in YAML about the talk, which the theme will parse to do lots of cool stuff. The same structured data about a talk is used to generate the list of talks on the [Talks page](https://academicpages.github.io/talks), each [individual page](https://academicpages.github.io/talks/2012-03-01-talk-1) for specific talks, the talks section for the [CV page](https://academicpages.github.io/cv), and the [map of places you've given a talk](https://academicpages.github.io/talkmap.html) (if you run this [python file](https://github.com/academicpages/academicpages.github.io/blob/master/talkmap.py) or [Jupyter notebook](https://github.com/academicpages/academicpages.github.io/blob/master/talkmap.ipynb), which creates the HTML for the map based on the contents of the _talks directory).

**Markdown generator**

The repository includes [a set of Jupyter notebooks](https://github.com/academicpages/academicpages.github.io/tree/master/markdown_generator
) that converts a CSV containing structured data about talks or presentations into individual Markdown files that will be properly formatted for the Academic Pages template. The sample CSVs in that directory are the ones I used to create my own personal website at stuartgeiger.com. My usual workflow is that I keep a spreadsheet of my publications and talks, then run the code in these notebooks to generate the Markdown files, then commit and push them to the GitHub repository.

How to edit your site's GitHub repository
------
Many people use a git client to create files on their local computer and then push them to GitHub's servers. If you are not familiar with git, you can directly edit these configuration and Markdown files directly in the github.com interface. Navigate to a file (like [this one](https://github.com/academicpages/academicpages.github.io/blob/master/_talks/2012-03-01-talk-1.md) and click the pencil icon in the top right of the content preview (to the right of the "Raw | Blame | History" buttons). You can delete a file by clicking the trashcan icon to the right of the pencil icon. You can also create new files or upload files by navigating to a directory and clicking the "Create new file" or "Upload files" buttons. 

Example: editing a Markdown file for a talk
![Editing a Markdown file for a talk](/images/editing-talk.png)

For more info
------
More info about configuring Academic Pages can be found in [the guide](https://academicpages.github.io/markdown/), the [growing wiki](https://github.com/academicpages/academicpages.github.io/wiki), and you can always [ask a question on GitHub](https://github.com/academicpages/academicpages.github.io/discussions). The [guides for the Minimal Mistakes theme](https://mmistakes.github.io/minimal-mistakes/docs/configuration/) (which this theme was forked from) might also be helpful.



---
layout: archive
title: "About Me"
permalink: /about/
author_profile: true
---

-->

## 👋 About Me
I am **Changyu Zeng**, a Ph.D. student in Computer Science and Software Engineering at **University of Liverpool**.  
My research focuses on **self-supervised learning**, **3D vision**, and **multimodal large language model**.

---

## 🎓 Education

- **Ph.D. in Computer Science and Software Engineering**,  
  University of Liverpool, UK (Dec 2021 – Present)

- **B.Eng. in Mechatronics and Robotic Systems**,  
  University of Liverpool, UK (Sep 2017 – Jun 2021, *First-Class Honors*)

---

## 📝 Publications

**Journal Papers**
1. **Changyu Zeng**, Wei Wang ,Anh Nguyen, Jimin Xiao, Yutao Yue. *Self-supervised learning for point cloud data: A survey. Expert Systems with Applications* (*ESWA*, JCR Q1, CCF C), 2024, 237: 121354.

**Conference Papers**
1.  **Changyu Zeng**, Yifan Wang ,Zimu Wang, Wei Wang, Zhengni Yang, Muyi Bao, Jiming Xiao, Ahn Nguyen, Yutao Yue.  *NUMINA: A Natural Understanding Benchmark for Multi-dimensional Intelligence and Numerical Reasoning Abilities.* *The 2025 Conference on Empirical Methods in Natural Language Processing* (*EMNLP 2025 Findings*, CORE A*, CCF B). 

2. Muyi Bao*, **Changyu Zeng***, Yifan Wang, Zhengni Yang, Zimu Wang, Guangliang Cheng, Jun Qi, Wei Wang. *Ftcformer: Fuzzy token clustering transformer for image classification*. *28th European Conference on Artificial Intelligence* (*ECAI 2025*, CORE A, CCF B).

3. **Changyu Zeng**, Zimu Wang, Jimin Xiao, Anh Nguyen, Kaizhu Huang, Wei Wang, Yutao Yue. *Monotcm: Semantic-depth fusion transformer for monocular 3d object detection with token clustering and merging*. *International Conference on Neural Information Processing* (*ICONlP 2024*, CORE B, CCF C).

4. **Changyu Zeng**, Wei Wang, Jimin Xiao, Anh Nguyen, Yutao Yue. *Self-supervised learning for point clouds through multi-crop mutual prediction*. *2023 IEEE 4th International Conference on Pattern Recognition and Machine Learning* (*PRML 2023*).

5. **Changyu Zeng**, Li Liu, Haocheng Zhao, Yu Zhang, Wei Wang, Ning Cai, Yutao Yue. *Causal unstructured pruning in linear networks using effective information*. *2022 International Conference on Cyber-Enabled Distributed Computing and Knowledge Discovery* (*CyberC 2022*).

**Under Review**
- **Changyu Zeng**, Jimin Xiao, Anh Nguyen, Xuming Hu, Wei Wang, Yutao Yue. *Core: Contrast and Reconstruction Combination Self-Supervised Point Cloud Representation Learning*. *Expert Systems with Applications* (*ESWA*, JCR Q1, CCF C).

- Zimu Wang, Yuqi Wang, Tong Chen, **Changyu Zeng**, Hongbin Na, Qi Chen, Qiufeng Wang, Anh Nguyen, Ling Chen, Jionglong Su, Haiyang Zhang, Wei Wang. *MEUR: A Benchmark for Evaluating Vision-Language Models on Multimodal Event Understanding and Reasoning*. *The Fifteenth Language Resources and Evaluation Conference* (*LREC 2026*, CORE B). 

---

## 💼 Internship Experience

- **Hardware Engineer**, Shanghai Baoyi Can Manufacturing Co., Ltd. (Jun – Aug 2020)  
  - Monitored production line parameters and optimized process efficiency.

- **Hardware & Software Engineer**, Quanzhou Weibo Industrial Robot Research Co., Ltd. (Jun – Aug 2019)  
  - Led robotic arm assembly and control system optimization.

---

## ✉️ Contact
- 📧 Email: [Zcy990406@outlook.com](mailto:Zcy990406@outlook.com)
<!-- - 🔗 GitHub: [hupeiyu21](https://github.com/) 
- 🔗 LinkedIn: [changyu-zeng]([https://www.linkedin.com/in/changyu-zeng/](https://www.linkedin.com/in/%E7%95%85%E5%AE%87-%E6%9B%BE-7b20a638b/))
-->


