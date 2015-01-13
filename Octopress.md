Basic information on local setup of the Octopress static aware blog as well as the git checkin and deploy process.

# Local Setup

* Local Octopress directory: Users/Chi/Workspace/octopress/
* https://github.com/ccphan/ccphan.github.io
* Local branch: **source**
* Remote branch on git hub for deployment: master
* wiki http://ccphan.com/wikiit/


# Preview Changes

```
$ rake generate
$ rake preview
```
You can view at <http://localhost:4000>

# Commit changes to repository

```
$ rake generate
$ git add .
$ git commit -m 'your message'
$ git push origin source    (where 'origin' reference a git repository in ./git/config and 'source' a branch name)
```
# Deploy changes to github page

```
$ rake generate
$ rake deploy
```

#  Creating a Post

```
$ rake new_post["Setting up a Blog"]  
# Creates source/_posts/2014-09-02-setting-up-a-blog.markdown
```

# You can use the post_url to link to your internal posts

{% raw %}
[link_text]({% post_url YYYY-MM-DD-your-internal-post %} "hover text")
{% endraw %}

# Escaping characters

To ensure that a particular content block won’t be parsed by Liquid and displayed ‘as is’ you can enclose the block contents in `{% raw %}` and `{% endraw %}` tag.

# Git setup guide
<http://rogerdudler.github.io/git-guide/>