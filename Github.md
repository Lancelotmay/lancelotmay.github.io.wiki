## How to avoid input user name and password when push to Github

If SSL key has been configured in github but username and password are still requested when pushing to github, it means https has been used when clone instead of SSL. 
For example:
 git clone https://github.com/Lancelotmay/lancelotmay.github.io.wiki.git
 git clone git@github.com:Lancelotmay/lancelotmay.github.io.wiki.git
will use different protocol when pushing to github.
This could be check by command
```
git remote -v
```

To avoid username and password, need to change the mode from https to ssl using following commands:
```
git remote rm origin
git remote add origin git@github.com:Lancelotmay/lancelotmay.github.io.wiki.git
git push --set-upstream origin master
``` 