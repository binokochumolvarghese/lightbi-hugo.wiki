Follow [quick start](https://gohugo.io/getting-started/quick-start/) guide to setup hugo and create a new site.

Prerequisites

- [Install Hugo](https://gohugo.io/installation/) - Make sure you install latest version of hugo.
- [Install Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

The below will create the new site in Hugo and download the Lightbi theme in your theme folder.

```
hugo new site <name of site>
cd <name of site>
git init
git submodule add https://github.com/binokochumolvarghese/lightbi-hugo themes/lightbi-hugo
echo "theme = 'lightbi-hugo'" >> config.toml
hugo server
```

After the above copy the contents of `exampleSite` to the `content` folder in your website.