# Mahjong Adventure: Tile Puzzle

Static website for Stralen Digital LLC. The public files are in site/. Styles and images are embedded for standalone previews. Extract the folder before navigating between pages.

## Connect GitHub and Netlify

1. Create an empty GitHub repository in the publisher account. Extract the website repository ZIP. Open a terminal in the folder containing netlify.toml. Replace REPOSITORY_URL with the empty repository's HTTPS URL.

```sh
git init -b main
git add site README.md netlify.toml .gitignore
git status
git commit -m "Add Mahjong Adventure website"
git remote add origin REPOSITORY_URL
git push -u origin main
```

2. In [Netlify](https://docs.netlify.com/start/add-new-project/) import the existing project from GitHub. Grant access to this repository. Choose main, repository root, no build command and publish directory site. Verify the preview and configure the approved domain with HTTPS.
3. Test every navigation link, the email link and a missing URL returning HTTP 404. Check narrow phones and desktop. Push a reviewed change and verify the deployed commit matches GitHub. Restore a known working deploy and revert the faulty commit if needed.
4. Set the published website in Play Console. For [AdMob verification](https://support.google.com/admob/answer/9363762?hl=en), copy the exact authorized seller record from the publisher account into site/app-ads.txt. Push it and verify /app-ads.txt returns plain text at the developer website root. No seller record is bundled until the publisher supplies it.

Keep credentials, source archives and signing files outside this repository. For local preview run python -m http.server 8080 --directory site and open http://localhost:8080/.
