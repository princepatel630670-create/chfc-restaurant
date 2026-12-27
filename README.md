# CHFC Fast Food Restaurant

Static, responsive CHFC restaurant website with menu, cart, WhatsApp ordering, and a Firebase-backed admin panel.

## Deploy with GitHub Pages

The `main` branch is deployed automatically using GitHub Actions. In **Settings → Pages**, set the build and deployment source to **GitHub Actions** if it is not selected automatically. After the first successful `Deploy CHFC website to GitHub Pages` run, the site is available at:

https://princepatel630670-create.github.io/chfc-restaurant/

## Firebase setup

The site uses the Firebase project configuration supplied for `chfc-b3e1e`. Firebase web API keys identify the project; they are not admin credentials. For the site to read/write data, enable **Email/Password** under Firebase Authentication and create the authorized admin user there.

1. In Firebase Console → Firestore Database → Rules, review and publish the rules in [`firestore.rules`](firestore.rules). These rules allow public menu reads and constrained order submissions, but reserve menu/settings writes and order reads/updates for authorized admins. They do not delete or migrate any existing data.
2. In Firebase Authentication, create the admin login and copy its UID.
3. In Firestore, create `admins/{AUTH_UID}` (the document ID must exactly match the UID). An empty document is sufficient. Do not grant admin access to an untrusted account.
4. Confirm Firestore has `site/data` with the restaurant/menu document. If it does not, the page uses the bundled sample menu; saving from the admin panel creates the document.
5. Ensure the Firebase project's authorized domains include `princepatel630670-create.github.io`.

The repository includes rules for reference and review; GitHub Pages cannot deploy Firestore rules. Publish them in Firebase Console (or deploy the same file using an appropriately authorized Firebase CLI) before enabling customer orders or admin edits. The site stores uploaded, resized dish images in the Firestore menu document; keep the total document below Firestore's 1 MiB limit.

## Admin panel

Open the site and choose **Admin** in the navigation. Sign in with the Firebase Authentication account whose UID is present in `admins`. The admin can view/update recent orders, edit restaurant details and dishes, upload dish photos, and change their password. Firestore rules independently enforce admin authorization; hiding the panel in the browser is not the security boundary.

## Local preview

Serve the repository over HTTP (ES modules do not work reliably from `file://`), for example:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.
