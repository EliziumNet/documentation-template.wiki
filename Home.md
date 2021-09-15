Welcome to the documentation-template wiki!

# ☢️ Gotychas

## Liquid

### HTML Comments

Do not work in .md files

So for example, I tried to comment out this in index.md:

```
<!-- {% include jumbotron.html title=site.title lead="Create a site from a basic bootstrap template" btn-text="Learn More" btn-link="about.html" %} -->
```

... but the content still got rendered. This is a markdown issue; the html comments mean nothing in markdown!

To comment in jekyll, use:

{% comment %}
blah
{% endcomment %}
