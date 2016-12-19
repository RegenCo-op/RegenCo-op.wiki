This guide will be a step-by-step on how to create an article in and publish it to the website using GitHub.

## Write an Article

Before you start writing the article, it would be a good idea to brush up on the [[article formatting guidelines|Article Formatting]].

***

1. Download and rename the template article:
  1. Right click on the following link and click save link as... to save it to your desktop. [ArticleTemplate.md](https://github.com/RegenCo-op/RegenCo-op/raw/master/docs/_articles/ArticleTemplate.md)

2. Open the file from step 1 in your favorite Markdown editor (a good online editor is [StackEdit](https://stackedit.io/editor)).
  - Using Stack Edit, for example, click on the "**#**" in the upper left corner.
  - Then click on "import from disk".
  - Then click "browse" and open the file from step 1.

3. Write the article. **Do not worry about pictures for now.**
  1. First, fill out the section in the top.
    - **Ingore the first line that says layout: article**
    - Delete the text that says "Article Title Goes Here" and fill it in with your article's title.
    - Delete the text that says "Unique-Article-Permalink-Goes-Here" and replace it with a phrase that is unique. **No spaces are allowed. Only letters (a-z), numbers (0-9), and dash(-) are allowed**. The easiest thing would be your article's title, replacing the spaces with dashes. The most important thing is that it **doesn't share a permalink with another article**.  
**_Make a note of what you typed here, as we will use it later, as follows:_** `Your-Permalink-Here`
  2. Now you can start writing your article after the last line with the three hyphens (---).
    - Make a note of where you want to put a picture, if any, but do not worry about how to insert it for now.
    - Keep in mind the [[article formatting guidelines|Article Formatting]].
    - Also remember to refer to the [Kramdown reference guide](https://kramdown.gettalong.org/quickref.html) if the text isn't formatting the way you want it to.
  3. Save the article, and rename it to the same permalink text you used in step 3. It will look like:  
`Your-Permalink-Here.md`

4. Using images:  **Skip to the next step if you _do not_ want to use any pictures**.
  1. Prepare the images:
    1. Make sure pictures you want to use are copyright free or are your own original work.
    2. Rename the files so that they **do not contain any spaces**.
    3. Make sure the files are .jpeg, .png, .gif, or .svg format (you can use this [online converter](http://image.online-convert.com/convert-to-jpg) if they are not).
    4. [Compress the files here](https://compressor.io/). Compressed images make the page load faster and improve user experience.
    5. Put all the images you want to use in a folder on your desktop. Name the folder the same as your permalink:  
`Your-Permalink-Here`
  2. Insert the images into the document:  
**Note: _Images you use here won't appear in any previews_**
    1. Using the markdown format, insert the images into the article wherever you want. The format you use will look like this: `![image description](/images/Your-Permalink-Here/Your-Image-Here.ext)`
    2. Make sure to replace `Your-Permalink-Here` with the same permalink text you used in step 3.
    3. Make sure to replace `Your-Image-Here.ext` with the image filename, and **don't forget to use the right filename extension**.

## Submit Your Article to GitHub

By now you should have your article written and named: `Your-Permalink-Here.md` along with your images folder named: `Your-Permalink-Here`. You are ready to submit your article to GitHub.

1. Either [sign into github](https://github.com/login) or [make a new account](https://github.com/join).