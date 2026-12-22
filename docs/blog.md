# Blog content and publishing

Published blog articles and their assets live in Cloudflare R2. A Git-tracked writing template stays in `suryami62/content/blog/` as a Markdown reference. The Hugo site is built and deployed to **Cloudflare Workers Static Assets** by the manual **Publish blog** GitHub Actions workflow.

## Storage and hosting layout

- R2 bucket: `suryami62-blog-content` (private, Standard storage)
- R2 prefix: `blog/`
- Local working copy: `suryami62/content/blog/` (template tracked in Git; articles copied from R2 are untracked)
- Worker: `suryami62` (`suryami62/wrangler.jsonc`)
- Assets directory: `suryami62/public` (Hugo build output)
- Custom domain: `suryami62.my.id`

```text
suryami62-blog-content/
└── blog/
    ├── _index.md
    ├── lorem-ipsum-dolor.md
    └── image/
        └── lorem-ipsum-dolor/
            └── 1797774687994.png
```

Mirror the `suryami62/content/blog/` structure exactly in R2. R2 has no object versioning, so keep a local backup of published articles. The tracked `_index.md` and `lorem-ipsum-dolor.md` are the writing template; the sample article has `draft: true`, so Hugo excludes it from production builds. Do not commit articles copied from R2.

## One-time setup

### 1. R2 bucket and rclone

1. Enable R2 in the Cloudflare dashboard (a payment method is required; usage within the free tier is still free).
2. Create a private R2 bucket named `suryami62-blog-content`.
3. Create an R2 API token with **Object Read & Write** permission scoped to that bucket. Note the Access Key ID, Secret Access Key, and Cloudflare Account ID.
4. Install rclone (v1.59 or newer) and configure it in `rclone.conf`:

```toml
[R2]
type = s3
provider = Cloudflare
access_key_id = <ACCESS_KEY_ID>
secret_access_key = <SECRET_ACCESS_KEY>
endpoint = https://<ACCOUNT_ID>.r2.cloudflarestorage.com
region = auto
no_check_bucket = true
```

`no_check_bucket = true` is required when using a bucket-scoped object token.

5. Upload the initial content from the local working copy:

```powershell
Test-Path .\suryami62\content\blog\_index.md
rclone copy .\suryami62\content\blog R2:suryami62-blog-content/blog --dry-run
rclone copy .\suryami62\content\blog R2:suryami62-blog-content/blog
```

### 2. Cloudflare Workers credentials

1. If this Cloudflare account has never used Workers, open **Workers & Pages** in the dashboard once so the account's `*.workers.dev` subdomain exists. A brand-new Worker needs it for the staging URL used before the custom domain cutover.
2. Create a Cloudflare API token using the **Edit Cloudflare Workers** template. Scope it to your Cloudflare account and the `suryami62.my.id` zone. The template includes the Workers deploy permission and Zone Workers Routes Write needed if you later declare the custom domain in `wrangler.jsonc`.
3. Add these GitHub Actions secrets in the site repository:

- `CLOUDFLARE_ACCOUNT_ID`
- `CLOUDFLARE_API_TOKEN`
- `R2_ACCESS_KEY_ID`
- `R2_SECRET_ACCESS_KEY`

The old `FIREBASE_SERVICE_ACCOUNT_SURYAMI62_57C20` secret is no longer used and can be deleted.

4. Merge the workflow branch into `main`. A `workflow_dispatch` workflow can only be triggered once it exists on the default branch.

## First publish and moving the custom domain

1. Run **Publish blog** once. The workflow copies R2 into `suryami62/content/blog/`, builds with `hugo --gc --minify`, and deploys `suryami62/public` to the `suryami62` Worker. The run log shows the Worker's `*.workers.dev` URL.
2. Verify the site on the `*.workers.dev` URL first. Production still points to the old Firebase Hosting site at this stage.
3. In Cloudflare **DNS > Records** for `suryami62.my.id`, delete the Firebase Hosting `A`, `AAAA`, or `CNAME` records for the hostname you are moving.
4. In **Workers & Pages > suryami62 > Settings > Domains & Routes**, add `suryami62.my.id` as a **Custom domain**. Cloudflare creates the DNS record and certificate automatically.
5. Confirm `https://suryami62.my.id` serves the Worker, then remove the old Firebase Hosting site/project if you no longer need it. Run **Publish blog** once more so IndexNow is notified after the domain is live.

The custom domain is intentionally not hardcoded in `wrangler.jsonc`, so the first deploy does not replace the live Firebase DNS record. After the cutover, you can optionally add this to `wrangler.jsonc` if you want the route managed in Git:

```jsonc
"routes": [
    { "pattern": "suryami62.my.id", "custom_domain": true }
]
```

## Write and publish

1. Copy `lorem-ipsum-dolor.md` to a new filename (or use it as a reference), then replace its title, date, description, tags, categories, aliases, image paths, and content for the new article. Keep `draft: true` while writing.
   - Set `draft: true` in front matter to keep an article out of production builds.
   - Hugo also excludes future-dated content (`date` or `publishDate` in the future) by default; run the workflow again after that date to publish it.
2. Upload changes to R2. `rclone copy` is the safe default because it never deletes remote objects:

```powershell
rclone copy .\suryami62\content\blog R2:suryami62-blog-content/blog --dry-run
rclone copy .\suryami62\content\blog R2:suryami62-blog-content/blog
```

To delete an article, remove it from R2 as well (dashboard, or `rclone delete R2:suryami62-blog-content/blog/<path>`). If you intentionally want an exact mirror, `rclone sync` works but deletes R2 objects that are not present locally; run it with `--dry-run` first and make sure `_index.md` exists locally. It also deletes the tracked template locally, so use `rclone copy` unless you really need a mirror.

3. Publish: GitHub → Actions → **Publish blog** → **Run workflow** (branch `main`), or:

```powershell
gh workflow run publish-blog.yml --ref main
```

The workflow copies R2 into `suryami62/content/blog/`, verifies `_index.md`, builds with `hugo --gc --minify`, deploys to Cloudflare Workers Static Assets, and submits the sitemap URLs to IndexNow.

## Local preview

Copy the latest content from R2, then start Hugo with drafts enabled. `rclone copy` is used here so the tracked template is not deleted:

```powershell
rclone copy R2:suryami62-blog-content/blog .\suryami62\content\blog --dry-run
rclone copy R2:suryami62-blog-content/blog .\suryami62\content\blog
Set-Location .\suryami62
hugo server -D
```

To preview the built Worker locally before deploying:

```powershell
Set-Location .\suryami62
hugo --gc --minify
npx wrangler dev
```
