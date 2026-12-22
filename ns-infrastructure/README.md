# NS Infrastructure Website

Static website for NS Infrastructure. The GitHub Pages entry point is `index.html` in the repository root.

## Publish with GitHub Pages

1. Make sure the contents of this project are at the **root of the GitHub repository**. The repository root should contain `index.html`, `about.html`, `contact.html`, `properties.html`, `css/`, `js/`, `data/`, and `admin/`.
   - Do not leave the whole project nested under another `ns-infrastructure/` directory if Pages is configured to publish `/(root)`.
2. Commit and push the files to the branch you want to publish, usually `main`.
3. In GitHub, open **Repository → Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the branch containing the website files and choose **/(root)** as the folder, then click **Save**.
6. Wait for the Pages deployment to finish, then open the URL shown in the Pages settings.

Branch-based GitHub Pages supports the repository root or `/docs`; it cannot publish an arbitrary nested directory. This project uses relative asset links so it can also work at a repository URL such as `https://OWNER.github.io/REPOSITORY/`.

## Fixing a 404

- Confirm that `index.html` is present at the selected branch and folder root.
- Confirm that the Pages branch and folder settings point to the location containing `index.html`.
- Use the exact URL displayed in **Settings → Pages**. A project site usually includes the repository name: `https://OWNER.github.io/REPOSITORY/`. The shorter `https://OWNER.github.io/` URL is for a user site whose repository is named `OWNER.github.io`.
- Check the repository's **Actions** tab for the latest Pages build/deployment status. After changing Pages settings or pushing files, wait for the deployment to complete.
- If the repository is private, confirm that the account/plan supports GitHub Pages for private repositories.

`firebase.json` and `.firebaserc` are for Firebase Hosting and do not configure GitHub Pages.

## Optional integrations

- Google Sheets lead collection: see [GOOGLE_SHEETS_SETUP.md](./GOOGLE_SHEETS_SETUP.md).
- Firebase admin, Firestore, and Storage: see [FIREBASE_ADMIN_SETUP.md](./FIREBASE_ADMIN_SETUP.md). Firebase services require a real project ID and Web App configuration in `js/firebase-config.js`.
