---
layout: page
title: GitHub Pages (This Site!!!)
permalink: /github-pages/
nav_order: 10
parent: Appendices
---
# GitHub Pages

This very site is hosted (as of 2026) using GitHub Pages, a service offered for free by GitHub. Its usage is quite straightforward, especially when it is already configured. A loose knowledge of how [GitHub](https://github.com/) works, and how to write a [markdown file](https://www.markdownguide.org/) (both very easy with a bit of research) is all you need to edit and improve upon this manual.

The reason this platform is so easy to work with is [Jekyll](https://jekyllrb.com/). Jekyll does all of the heavy lifting in terms of html, css, and website stuff (I honestly don't really understand web design). It also allows for themes to be easily implemented into created sites. This site uses [Just the Docs](https://just-the-docs.com/) as its theme *(the link there is incredibly useful for understanding customization of this site)* which exists as a separate GitHub repository containing even more complicated web design stuff. In other words, the work has already been done by many people before us and we get to benefit for free.

<center><img src="../figures/vscode.png" alt="Visual Studio Code Window" width="500"></center>
I personally like to use [Visual Studio Code](https://code.visualstudio.com/) to open a clone of the [GitHub Repository](https://github.com/UBCBG-Curatorial-Team/UBCBG-Plant-Records-Manual) on my own computer for ease of editing. Through the [GitHub Desktop](https://desktop.github.com/download/) app, it is possible to pull and push a GitHub repository to and from your computer, and create pull requests. Visual Studio Code also has similar functionality (although I find its implementation harder to use) but it has a very useful merge manager that can be opened directly through GitHub Desktop to sort out any version conflicts *(very convenient, I know)*.

{: .note }
The live site is deployed from the `main` branch of the repository. This means that pull requests from other branches must be merged to `main`, and then `main` must be redeployed. Redeployment is typically automatic but requires troubleshooting at times. If issues remain when redeploying, check the [GitHub status page](https://www.githubstatus.com/) to see if pages, or actions are experiencing downtime.

---

### Creating a new page

<img align="right" src="../figures/page_directories.png" alt="the directory structure of pages" width="200">
Adding a new page is as simple as adding a new markdown file. The site directory has a structure of folders that are not strictly necessary (for Jekyll, that is) but make things a lot more manageable. There is the `pages` folder, within which there is `mainpages` and `subpages` *(and `notes`, but this is not visible on the final site)*. Main pages are what are shown at the left navigation bar and are not within a dropdown menu. Anything that *is* within a dropdown menu is a subpage and is categorized by the `mainpage` it is under. 
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

{: .note }
In the case of the IrisBG section of the manual, there are sub subpages. These are within dropdowns within dropdowns. Adding these elsewhere could be very useful, but can make things harder to navigate in the backend and could impact manual navigation in general.

<img align="right" src="../figures/frontmatter.png" alt="an example frontmatter" width="300">
**Add a new file with a descriptive name and the extension `.md` to the relevant directory** (`mainpages` or `subpages`) to create the page. You must now add the frontmatter of the page. The frontmatter contains information like the page layout, title, address, navigation order, and parentage (if a subpage). 

>*The identity of a page as a `mainpage` or `subpage` is **not** determined by its directory, but instead by parentage in the frontmatter.*

**The frontmatter** is at the very top of the markdown file, found between the two sets of `---`. It lists the page properties in the format `<property>: <option>`. In the example, the layout is `page` (`layout: page`) which is what we nearly (if not entirely) always use. Other required information is `title`, and `permalink` (the URL address snippet), both of which should be named in a way that makes sense for anyone else who views the source code *(the shorter the better, within reason)*. 

**To make a page a subpage**, set the `parent` field to ***exactly*** match the `title` field of an existing page. Any page can be a parent page, but it must be visible in navigation for its subpages to be visible in navigation. 
>*if you would like to hide a page from the navigation bar (it will still be searchable), use `parent: hidden`.*

**To properly order pages** in the navigation bar, the `nav_order` field must be specified in the frontmatter. This will order the pages numerically by `nav_order` rank, and pages with the same `nav_order` will be grouped together in a random order within their grouping.

**The contents of the page** are anything found after the frontmatter. This must be formatted using markdown (see the [Markdown Guide](https://www.markdownguide.org/) for useful resources) which can take some getting used to compared to the usage of conventional word processors.

{: .warning}
GitHub pages seems to use a modified version of Markdown with some minor differences.

### Adding Assets and Figures
Any images or other assets should be added to either the `figures` or `assets` folders in the repository. This is purely for the sake of organization and keeping the root directory tidy, but it also makes specifying the paths to these files much easier as only the file name will change as opposed to the whole path. This is very nice when adding images as the path is *always* `../figures/[file name]`.

If you would like to edit an image, replacing the image file with an *identically* named, edited image file is all you need to do (make sure the updated image is put in the same folder as the original). 

---

## List of resources
>-- [Our GitHub Repository](https://github.com/UBCBG-Curatorial-Team/UBCBG-Plant-Records-Manual) --- changes to the `main` branch show up on the live site<br>
>-- [Visual Studio Code](https://code.visualstudio.com/) --- useful environment for editing files<br>
>-- [GitHub Desktop](https://desktop.github.com/download/) --- can clone the repo onto your own computer and push changes to GitHub<br>
>-- [Jekyll](https://jekyllrb.com/) --- info on how to set up and manage a Jekyll site in general<br> 
>-- [Just the Docs](https://just-the-docs.com/) --- info on how to configure a site using this specific theme <br> 
>-- [Markdown Guide](https://www.markdownguide.org/) --- very useful information when populating a page with information<br>
>-- [UBC Library Research Commons](https://ubc-library-rc.github.io/intro-jekyll/) --- less in-depth guide but easier to digest when starting out<br>
>-- [Official GitHub Pages Documentation](https://docs.github.com/en/pages)<br>
>-- [GitHub Status](https://www.githubstatus.com/) --- allows for checking is GitHub services (like Pages) are experiencing outages

---

### A General Style Guide

Each page starts with a title (a line starting with `#` that matches the page name). Headers for subsections use `###` at the start of the line. Anything below a header should be regular text, but bold text (text surrounded by two sets of two `*`--like`**text**`) can be used for emphasis or to start a paragraph as a sort of "header."

***Italics*** can be used well for emphasis *within* a paragraph, or as a note about an associated paragraph (see [here](/UBCBG-Plant-Records-Manual/github-pages/#:~:text=if%20you%20would%20like%20to%20hide%20a%20page%20from%20the%20navigation%20bar)). 

{: .note}
The formatting used for that note is `>*write your text here*`, with `>` specifying an indent with a line.

**For bulleted lists**, this theme looks best (in my opinion) when using the format `>-- text`. This creates an en-dash-bulleted list that is also slightly indented with a vertical line. Each line (except for the last) must be followed by `<br>` (break) to make sure that the next item starts on a new line.

**Callouts** are a feature of the Just the Docs theme. These allow for the highest level of emphasis that I have been using in the creation of this site. Configuration of *new* callout types is done in the `_config.yml` file (see [Just the Docs documentation](https://just-the-docs.com/docs/ui-components/callouts/)).

{: .note}
To make a callout like this, simply type `{: .note }` into one line (make sure the line above is empty), and then on the line below, type the text that you would like to display. Make sure there is an empty line below the text. This text is enclosed in a green box, but a warning callout (`{: .warning }`) would produce a red box. Feel free to configure more callout types in `_config.yml`!

---

**Linking to specific text on a given page** can be done by only slightly tweaking the address within the markdown link. A regular markdown link follows the format `[display text](address)` (e.g., `[Markdown Guide](https://www.markdownguide.org/)`). To refer to specific text on the linked page, add `#:~:text=` to the end of the link to the page, followed by the text you would like to link to. An example of this is `[example](/UBCBG-Plant-Records-Manual/github-pages/#:~:text=if%20you%20would)`. Click on this [example](/UBCBG-Plant-Records-Manual/github-pages/#:~:text=if%20you%20would) link to see it in action!

{: .note }
You may notice the `%20` present in the above example. This is the URL escape code for a space, since a space would interrupt the URL. Other characters and symbols, such as `/`, `&`, etc. all have [URL escape codes](https://docs.microfocus.com/OMi/10.62/Content/OMi/ExtGuide/ExtApps/URL_encoding.htm) that must be used instead of the symbol itself in a URL to function properly.