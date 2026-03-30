# Copy Media to Brand

Given a brand name and its website URL, scrape all media assets from the website, save them locally in a named folder, and upload them to the brand's Fermat account using `upload_media`.

## Usage

```
/copy-media-to-brand
```

Then provide:
- **Brand name**: e.g. "ReFine Skincare"
- **Website URL**: e.g. "https://refineskincare.com"
- **Fermat org** (optional): The Fermat org to upload to. If not specified, search for the brand by name using `search_organizations`.

## What this skill does

1. Fetches the brand's website and crawls it for all image and video asset URLs
2. Downloads each asset locally into a folder named after the brand (e.g. `~/brand-media/ReFine Skincare/`)
3. Searches Fermat for the brand's org using `search_organizations` (unless org_id is provided)
4. Uploads each downloaded asset to the Fermat org using `upload_media`
5. Reports completion when all assets are uploaded

## Guidelines

### Step 1 — Crawl the website for media
Use `WebFetch` to fetch the homepage and key pages (homepage, `/shop`, `/products`, `/collections`, etc.). Parse the HTML for:
- `<img src="...">` and `srcset` attributes
- `<video src="...">` and `<source src="...">` tags
- CSS `background-image: url(...)` references
- Open Graph `og:image` meta tags
- Any direct links to `.jpg`, `.jpeg`, `.png`, `.webp`, `.gif`, `.mp4`, `.mov` files

Deduplicate URLs. Skip tiny icons, favicons, and tracking pixels (usually < 1kb or under 50x50px).

### Step 2 — Download assets locally
Use Bash to create the folder and download each asset:
```bash
mkdir -p ~/brand-media/<BrandName>
curl -o ~/brand-media/<BrandName>/<filename> "<asset_url>"
```
Derive `<filename>` from the URL path. Preserve the original file extension.

### Step 3 — Find the Fermat org
Use `search_organizations("<brand name>")` to get the destination `org_id`.

### Step 4 — Upload to Fermat
For each downloaded file, call:
```
upload_media(
  org_id = <destination org_id>,
  file_name = <filename>,
  file_url = <original asset URL from the website>,
  asset_type = "image"  # or "video_9x16" for video files
)
```

> **Note:** Pass the original CDN/website URL as `file_url` — Fermat fetches the file from that URL directly. You do not need to upload the local file binary.

### Asset type mapping
- `.jpg`, `.jpeg`, `.png`, `.webp`, `.gif` → `asset_type: "image"`
- `.mp4`, `.mov`, `.webm` → `asset_type: "video_9x16"`

### Parallel uploads
Upload 10 assets at a time in parallel (single message with 10 tool calls). Wait for each batch before starting the next.

### Progress tracking
After each batch, report running count: e.g. "45/120 uploaded to Fermat".

## Example

User: "Fetch media from ReFine Skincare at refineskincare.com and upload to their Fermat account"

Steps:
1. `WebFetch("https://refineskincare.com")` → parse all image/video URLs
2. `WebFetch("https://refineskincare.com/collections/all")` → get product imagery too
3. Deduplicate and filter to real media assets
4. `mkdir -p ~/brand-media/ReFine\ Skincare && curl -o ...` for each asset
5. `search_organizations("ReFine Skincare")` → get org_id
6. Upload in parallel batches of 10 using `upload_media`
7. Confirm: "All 87 assets downloaded and uploaded to ReFine Skincare's Fermat account ✓"
