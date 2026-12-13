# HSBC BCC 2027 · Design Portfolio

A one-page link list in the 2027 white facet theme.

## Add or change links
Open `index.html` and edit the `LINKS` list near the top:

```js
{ tag: "Identity", caption: "Profile Pictures", link: "https://drive.google.com/..." },
```

Set Google Drive links to **Anyone with the link → Viewer**, or visitors won't be able to open them.

## Run locally
Double-click `index.html`, or run:

```
python -m http.server 8000
```

Then open http://localhost:8000.

## Push to GitHub and get a link
```
git init
git add .
git commit -m "Portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/hsbc-bcc-2027-portfolio.git
git push -u origin main
```

Then, on GitHub, open the repo and go to **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.
After about a minute the site is live at:
`https://YOUR-USERNAME.github.io/hsbc-bcc-2027-portfolio/`

## Update later
```
git add .
git commit -m "Add links"
git push
```
