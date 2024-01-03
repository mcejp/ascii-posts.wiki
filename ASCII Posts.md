_ASCII Posts_ are snippets of my personal notes. They are exported periodically from my personal knowledge base. They are published in the hope that they may be of use to someone, without requiring the effort of full-scale blog articles.

The original idea was to use 80-column monospace ASCII for the posts, but it looked like ass. So, now it's Markdown instead. Since the posts are rendered by GitHub, all features of GitHub Flavored Markdown can be used, such as [Mermaid diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams). For now, only text content is exported, no images.

Publishing the notes as a GitHub Wiki gives us hosting and versioning for free. Publishing as Gists would also get us comments, but at the cost of ugly URLs.

This is how it works:
- the 'master copy' of each post is a _note_ in my Joplin notebook
- a [script](https://github.com/mcejp/ascii-posts) periodically exports the latest version of all posts using the [Joplin Data API](https://joplinapp.org/help/api/references/rest_api/)
- the posts are pushed to a GitHub Wiki

### Flow chart test

```mermaid
graph LR;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```

### Unsolved issues
- post titles must be valid file names (no forward slashes)
	- can work around by substituting special characters with Unicode look-alikes
- different interpretations of newlines between Joplin & GitHub
