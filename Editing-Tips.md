
## Examples and tips from the OASIS specification template

### Figures and Captions

FIGURE EXAMPLE:

The caption is best placed ABOVE figure, so a hyperlink to it will actually display the figure, instead of rendering the figure off the screen above the caption. The same placement should be used for table captions.

```markdown
#### Figure 1 -- Title of Figure

![image-label should be meaningful](images/image_0.png)
```

```markdown
#### Figure 2 -- OpenC2 Message Exchange

![message exchange](images/image_1.png)
```

### Page Breaks

The OASIS style for paged publications (PDF or word processor documents) includes a page break and line rule before the heading of each major section.

Add horizontal rule lines using the horizontal rule tag (`<hr>`) into the HTML code where page breaks are desired in the PDF - in particular, before each major section.

Or use `-------` as a line in Markdown.

### Section Headings

OASIS style typical point sizes for headings:

- h1{font-size:18pt}
- h2{font-size:14pt}
- h3{font-size:13pt}
- h4{font-size:12pt}
- h5{font-size:11pt}

Also - for main title - 24pt.

Titles, subtitles, and section headings should use the light blue color "color: #446CAA;"

normal text and headings should use: font-family: LiberationSans, Arial, Helvetica, sans-serif; font-size:12pt;

#### 2.1.1.1 Level 4 Example Heading

text.

##### 2.1.1.1.1 Level 5 Example Heading

This is the deepest level to be used in markdown, because six # gets transformed into a Reference tag.

### Pandoc tips

Here is a customized command line which will generate HTML from this markdown file (named niem-model-v6.0-psd01.md), if needed:

```sh
pandoc -f gfm -t html niem-model-v6.0-psd01.md -c styles/markdown-styles-v1.7.3a.css --toc --toc-depth=5 -s -o niem-model-v6.0-psd01.html --metadata title="NIEM Model Version 6.0"
```

NOTES:

- The two .css files included in the "styles" directory are also online:
  - https://docs.oasis-open.org/templates/css/markdown-styles-v1.7.3.css
  - https://docs.oasis-open.org/templates/css/markdown-styles-v1.7.3a.css (this one produces HTML that resembles the github display more closely, especially for blocks of code)
- If you want to use one of the included .css files in pandoc, or develop a different .css file, simply link to it (using -c styles/markdown-styles-v1.7.3a.css) instead of the online files.

OASIS staff are currently using pandoc 3.0 from https://github.com/jgm/pandoc/releases/tag/3.0.

This also requires the presence of a .css file containing the HTML styles (like styles/markdown-styles-v1.7.3.css).

Note this command generates a Table of Contents (TOC) in HTML which is located at the top of the HTML document, and which requires additional editing in order to be published in the expected OASIS style. This editing will be handled by OASIS staff during publication.

A TC may use other ways to generate HTML from markdown, and may generate a TOC in a different way.

## Git tips

### Line endings

Before committing text files to the repo, make sure your git config line endings are set to commit as LF, not CRLF.

From the project folder, set one of the following:

- `git config core.autocrlf input` - Checkout as is, commit as LF
- `git config core.autocrlf true` - Checkout as CRLF, commit as LF

Notes:

- Add the `--global` flag after `git config` to apply this setting to all repos
- See https://www.git-scm.com/book/en/v2/Customizing-Git-Git-Configuration#_formatting_and_whitespace for more
