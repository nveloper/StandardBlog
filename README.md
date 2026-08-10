# StandardBlog

## Introduction
StandardBlog is a database-free markdown blog engine. It uses only markdown files for content management, making it lightweight and easy to maintain. The project provides two different environments: an internal Node.js server for dynamic rendering, and a static build version designed specifically for GitHub Pages.

## Usage

### Server(Live)
This environment is a dynamic Node.js express server. It reads and serves your markdown files on the fly.
1. Navigate to the InternalServer directory.
2. Run "npm install" to install the required dependencies.
3. Run "npm start" to launch the local server.
4. The server will dynamically read the markdown files located in the docs directory.

### GitHub Pages
This environment is a static version of the blog. It pre-builds a JSON tree and a search index from your markdown files so that it can be hosted statically.
1. Navigate to the GitHubPage directory.
2. Run "node ghp_build.js" to generate the required JSON files from the docs directory.
3. Upload the contents of the GitHubPage directory to your GitHub repository.
4. Enable GitHub Pages in your repository settings to serve the blog.

## Format Information
To ensure your posts are parsed correctly, follow this specific format when creating markdown files in the docs directory.

Frontmatter: Use YAML frontmatter at the very top of your file to specify metadata. You can include "author" and "date" fields.

Title: Use a single H1 heading (one hash symbol) for the title of your post right after the frontmatter.

Thumbnail: The first image found in the markdown file will be automatically used as the thumbnail for the post. You can use standard markdown image syntax or HTML image tags.

Excerpt: The system automatically generates a 120-character excerpt from the plain text of your post.

Example format:

---
author: John Doe
date: 2026-08-10
---

# Your Post Title

Your post content starts here. The first 120 characters will be extracted as the excerpt for the post list.
