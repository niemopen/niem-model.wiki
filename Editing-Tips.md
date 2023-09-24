
## Examples and tips from the OASIS specification template

### Figures and Captions

FIGURE EXAMPLE:

The caption is best placed ABOVE figure, so a hyperlink to it will actually display the figure, instead of rendering the figure off the screen above the caption. The same placement should be used for table captions.

#### Figure 1 -- Title of Figure

![image-label should be meaningful](images/image_0.png)

```markdown
#### Figure 1 -- Title of Figure

![image-label should be meaningful](images/image_0.png)
```

#### Figure 2 -- OpenC2 Message Exchange

![message exchange](images/image_1.png)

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

## Git tips

### Line endings

Before committing text files to the repo, make sure your git config line endings are set to commit as LF, not CRLF.

From the project folder, set one of the following:

- `git config core.autocrlf input` - Checkout as is, commit as LF
- `git config core.autocrlf true` - Checkout as CRLF, commit as LF

Notes:

- Add the `--global` flag after `git config` to apply this setting to all repos
- See https://www.git-scm.com/book/en/v2/Customizing-Git-Git-Configuration#_formatting_and_whitespace for more
