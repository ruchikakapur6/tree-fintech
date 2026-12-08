# How to publish an Insight

## Writing a post

1. Go to **/admin** on your site (for example `https://tree-fintech-production.up.railway.app/admin`).
2. Choose **Sign In Using Access Token** and paste your GitHub token. The browser remembers it.
3. Open **Insights → New Insight**.
4. Fill in the title, date, writers (pick one or more), summary and the article.
5. Click **Save**. The article is live on the Insights page within a couple of minutes.

To keep a post hidden while you work on it, switch on **Save as draft** and save. Switch it off when it's ready.

## Adding a writer

Open **Team → Writers**, click **Add Writer**, and fill in their name, role, short bio, LinkedIn link and photo.
They then appear in the **Writers** list on every post.

## The GitHub token (one-time setup)

1. On GitHub, open **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Name it `Insights editor`, set the expiry to the longest allowed, and under **Repository access** choose **Only select repositories → tree-fintech**.
3. Under **Permissions → Repository permissions**, set **Contents** to **Read and write**.
4. Click **Generate token** and copy it. Paste it into the editor's sign-in box.

Keep the token private, like a password. If it expires or leaks, delete it on GitHub and generate a new one.

## Behind the scenes

Posts are saved as Markdown files in the `posts` folder and writers in `authors.json`.
You can still edit those files on GitHub directly if you ever need to.
