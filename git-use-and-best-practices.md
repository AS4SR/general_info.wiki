## git procedures / use:

### General `git` procedure is as follows:
* initialize or fork the repository you want to make or change through the github.com interface
* log into your Ubuntu machine and open a Terminal window (Ctrl-Alt-T) to edit the files:
    * Initially (first-time only), `git clone` the repository you care about to your computer, e.g.,

            $ cd ~
            $ mkdir -p github_pulls && cd github_pulls
            $ git clone -b ubuntu-16.04-xenial https://github.com/cmcghan/vagrant-rss.git

* make your changes to your files, e.g.,

        $ cd ~/github_pulls/vagrant-rss  
        $ gedit README.md &

* when you are finished editing what you need to edit for a piece of your work...
    * go to the top folder of your checkout

            $ cd ~/github_pulls/vagrant-rss

    * add your changes to your local git repository copy ('stage' your changes); interactive changes are recommended, try:

            $ git add -i

    * once you've added everything, use `git commit -m "your message here"` to add messages, e.g.

            $ git commit -m "made changes to README documentation"

    * at this point, you can edit more and then repeat your `git add` and `git commit` steps...
    * ...or you can push your changes to the github.com repositories, via:

            $ cd ~/github_pulls/vagrant-rss
            $ git push

        * note that the website (github.com) will ask for your GitHub username and password before pushing the locally-committed changes to the server

### To include/upload empty directories, use:

    $ touch .keep

in the folder(s) you wish to be uploaded to github, then do a `git add` to those directories(/the `keep` files within each of those subfolders).

## Additional references

### For markdown text (for your README.md files):
* [Markdown basics](http://markdown-guide.readthedocs.io/en/latest/basics.html) and [Markdown cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
* Nesting codeblocks within a list: [link](http://meta.stackexchange.com/questions/3792/how-to-nest-code-within-a-list-using-markdown)
* adding spaces/indentation using html (`&nbsp;`), see: [link](http://stackoverflow.com/questions/6046263/how-to-indent-a-few-lines-in-markdown-markup)