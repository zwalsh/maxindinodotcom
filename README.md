# maxindino.com

Your very own website! Everything in the `docs` folder is the website. Whatever you put there shows up on the internet.

## Look at it on your computer

Double-click `docs/index.html` to open it in your browser. After you change a file, save it and refresh the browser.

## Put your changes on the internet

```
git add .
git commit -m "Say what you changed"
git push
```

Wait a minute, then go to https://maxindino.com.

## Useful git commands

- `git status`: shows what you changed
- `git diff`: shows exactly which lines changed
- `git log`: shows every save you've made so far
- `git restore docs/index.html`: undoes changes you haven't committed yet

## Deploy the site

Deploy the site with the deploy script. Put what you changed in quotes and enter
your ssh key password:

```sh
./deploy.sh "I changed something!!"
```

## Rules for the public internet

- Don't put your school, your town, personal information, or photos of your face on the site.
- Ask before uploading a photo. Grown-ups will remove its hidden location data first.
