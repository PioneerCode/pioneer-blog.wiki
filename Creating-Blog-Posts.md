> The user experience surrounding creating a Blog Post, at the moment, is evolving. I am open to discussing how to make this simpler for anyone using this project.  If you have suggestions, please file an [Issue](https://github.com/PioneerCode/pioneer-blog/issues) and let's talk about it. 😄 

Blog posts are created by storing raw HTML in the Article & Excerpt tables.  To accomplish this you can do one of two things.

### Enter HTML using the admin portal 

![](https://github.com/PioneerCode/pioneer-blog/blob/master/assets/article-editor.png)

When this icon is clicked, a modal will appear with a `<textarea></textarea>` on the left and a **preview** on the right. Enter your raw HTML int the **textarea** and save it to update the Article & Excerpt records in the database. 

### Import HTML from a file using the admin portal. 

![](https://github.com/PioneerCode/pioneer-blog/blob/master/assets/article-import.png)

- In the `..\src\Pioneer.Blog\wwwroot\blogs` create a new folder that matches your new Blog Posts url.
- In that folder create a **article.html** and **excerpt.html** file.
- Add HTML off your choosing to both of these files. 
- In the admin portal, click the import icon shown above to import the HTML directly from these files. 

> Both of these methods are still in development.  If you find bugs or have suggestions to improve the UX, please be sure to file an [Issue](https://github.com/PioneerCode/pioneer-blog/issues).