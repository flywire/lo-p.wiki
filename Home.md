Welcome to the lo-p wiki!

# Installation

1. Install python: **https://www.python.org/downloads/**
1. Install Material for MkDocs: **https://squidfunk.github.io/mkdocs-material/getting-started/**
1. Create repository in a folder:
    ```
    git clone https://github.com/flywire/lo-p.git
    ```

# [Previewing as you write](https://squidfunk.github.io/mkdocs-material/creating-your-site/#previewing-as-you-write)

1. Start the mkdocs server from the directory containing the `mkdocs.yml` file:
    ```
    mkdocs serve
    ```
1. Point your browser to **[localhost:8000](localhost:8000)**

# Releases

https://github.com/flywire/lo-p/releases

# Publishing site with [MkDocs](https://squidfunk.github.io/mkdocs-material/publishing-your-site/#with-mkdocs)

Deploy project documentation manually, you just invoke
the following command from the directory containing the `mkdocs.yml` file:

```
mkdocs gh-deploy --force
```