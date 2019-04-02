Welcome to the gwu-sweden.org wiki!

The gwu-sweden.org website is fully static (everyone sees the same stuff) which is great because that lets us host it here with GitHub pages. The HTML is not written by hand though, but is rather a Python website using [Flask](http://flask.pocoo.org/) to generate the HTML, which is then "frozen" into static HTML before being deployed to GitHub.

## Making changes to the site

Start by cloning the repository so that you get the files to your local hard drive (you want to be on the master branch, which is default). `cd` into the directory and run it like any other Flask app, maybe with ```FLASK_APP=main.py FLASK_DEBUG=true flask run```. Browsing to localhost:5000 you should see the site running on your computer. ✨ 

If you want to make changes you probably want to [make a git branch](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging). You can make changes and preview them locally, when you're done just push your branch and make a Pull Request and we'll have a look at it, merge it in when everything is good and hopefully it will magically arrive at gwu-sweden.org. Woop! 🎉 
