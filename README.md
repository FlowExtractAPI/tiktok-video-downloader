**[TikTok Transcript & Video Scraper](https://apify.com/dz_omar/tiktok-video-downloader?fpr=smcx63)** turns **any TikTok video URL into structured data** — the **spoken transcript** (text, timestamped segments, SRT or WebVTT), **58 metadata fields**, **creator profile stats** and an optional **no-watermark MP4 download**. No login, no API key.

Perfect for **content researchers**, **marketers and social listening teams**, and **AI/RAG pipelines** that need TikTok speech as text.

## What does TikTok Transcript & Video Scraper do?

- 📝 **Transcripts** — spoken content as plain text, timestamped segments, SRT or WebVTT.
- 🌍 **Language choice** — pick which caption track you get when a video has several.
- 📊 **58 fields per video** — upload date, engagement stats, hashtags, mentions, sound details, AI-content flags.
- 👥 **Creator data** — handle, bio, followers, total likes, video count, verified status.
- 🎬 **No-watermark links** — direct MP4 URLs at 30 or 60 FPS, plus optional permanent downloads.
- 🔄 **Resumable runs** — state survives migration, timeout and abort.
- 🛡️ **Block handling** — detects TikTok's firewall challenge and rotates proxy sessions automatically.

### What data can you extract from TikTok videos?

| Category | Fields |
|---|---|
| Video | `videoId`, `webVideoUrl`, `directUrl`, `title`, `createTime`, `hashtags`, `mentions`, `duration`, `quality` |
| Engagement | `viewCount`, `likeCount`, `commentCount`, `shareCount`, `collectCount`, `repostCount` |
| Creator | `authorUsername`, `author`, `authorVerified`, `authorFollowers`, `authorLikes`, `authorBio` |
| Sound | `musicTitle`, `musicIsOriginal` |
| Transcript | `transcript.available`, `language`, `source`, `availableLanguages`, `text`, `segments`, `srt`, `wordCount` |
| Download | `download.available`, `url`, `status`, `fileSizeHuman` |

### Why use it on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring**, **integrations** (Make, Zapier, n8n, webhooks) and **residential proxies** without managing infrastructure. A run summary is written to the key-value store under `RUN_SUMMARY`.

## How to scrape TikTok transcripts and videos

1. Open [TikTok Transcript & Video Scraper](https://apify.com/dz_omar/tiktok-video-downloader?fpr=smcx63) in Apify Console.
2. Paste video URLs into **Video URLs** — standard, `vm.tiktok.com` short links and mobile links all work.
3. Keep **Include transcript** on and choose the **formats** (text, segments, SRT, VTT) and **preferred language**.
4. Turn on **Download video** only if you need permanent MP4 files; enable a residential proxy.
5. Click **Start**, then download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape TikTok transcripts?

You pay for results, not runtime:

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| Video scraped | $0.001 | $0.0006 | $0.0004 | $0.0003 |
| Transcript extracted | $0.0012 | $0.0009 | $0.0008 | $0.0007 |
| Video downloaded (downloads on) | $0.002 | $0.0018 | $0.0016 | $0.0014 |
| Actor start | $0.005 | $0.002 | $0.002 | $0.002 |

- **1,000 videos with transcripts** cost about **$2.20** on the FREE plan price and **$1** on GOLD.
- Failed videos are never charged; videos with no speech are charged as a scrape only.
- Downloads hand the transfer to [Universal Downloader](https://apify.com/dz_omar/universal-downloader?fpr=smcx63), which runs as a second Actor in your account with its own charge — that's why the download event here is priced low.

## Input and output examples

### Input

```json
{
    "videoUrls": [
        { "url": "https://www.tiktok.com/@username/video/1234567890" },
        { "url": "https://vm.tiktok.com/ABC123" }
    ],
    "includeTranscript": true,
    "transcriptFormats": ["text", "segments", "srt"],
    "preferredLanguage": "auto",
    "proxyConfig": { "useApifyProxy": true, "apifyProxyGroups": ["RESIDENTIAL"] }
}
```

| Field | Default | Description |
|-------|---------|-------------|
| `videoUrls` | — (required) | TikTok video URLs |
| `includeTranscript` | `true` | Extract the spoken transcript |
| `transcriptFormats` | `["text","segments"]` | Any of `text`, `segments`, `srt`, `vtt` |
| `preferredLanguage` | `auto` | Caption language to prefer, e.g. `eng-US`; `auto` = the video's original |
| `preferredFps` | `60` | `30` or `60` |
| `downloadVideo` | `false` | Store MP4 files on Apify |
| `proxyConfig` | — | Residential strongly recommended |

### Output (abbreviated)

```json
{
    "videoId": "1234567890",
    "webVideoUrl": "https://www.tiktok.com/@username/video/1234567890",
    "directUrl": "https://v16-webapp-prime.tiktok.com/...",
    "title": "Video caption text",
    "createTime": "2026-04-02T15:22:04.000Z",
    "hashtags": ["cooking", "recipe"],
    "authorUsername": "username",
    "authorVerified": true,
    "authorFollowers": 4800000,
    "viewCount": 734500,
    "likeCount": 24600,
    "commentCount": 181,
    "duration": 8,
    "musicTitle": "original sound",
    "transcript": {
        "available": true,
        "language": "eng-US",
        "source": "ASR",
        "isAutoGenerated": true,
        "wordCount": 42,
        "availableLanguages": ["eng-US", "spa-ES"],
        "text": "Full spoken transcript as a single string",
        "segments": [
            { "start": "00:00:00.380", "end": "00:00:03.600", "startSeconds": 0.38, "endSeconds": 3.6, "text": "First line of speech" }
        ],
        "srt": "1\n00:00:00,380 --> 00:00:03,600\nFirst line of speech\n",
        "error": null
    },
    "download": {
        "available": true,
        "url": "https://api.apify.com/v2/key-value-stores/.../records/...",
        "status": "completed",
        "fileSizeHuman": "1.5 MB"
    },
    "success": true
}
```

### Dataset views

Overview · Transcripts · Engagement · Creator Data · Sounds · Download Links · Failed Extractions.

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[TikTok Ad Library Scraper](https://apify.com/dz_omar/tiktok-ad-library-scraper?fpr=smcx63)** | Creator Posts, Targeting & Reach |
| **[Skool Scraper Pro](https://apify.com/dz_omar/skool-scraper-pro?fpr=smcx63)** | Skool communities by keyword: courses, lessons, posts, comments & video downloads |
| **[Instagram Story Downloader](https://apify.com/dz_omar/instagram-story-downloader?fpr=smcx63)** | Highlights to MP4 & JPG, No Login |
| **[TikTok Shop Reviews Scraper](https://apify.com/dz_omar/tiktok-shop-reviews-scraper?fpr=smcx63)** | 16 Markets, Photos & Ratings |
| **[Facebook Ads Scraper Pro](https://apify.com/dz_omar/facebook-ads-scraper-pro?fpr=smcx63)** | Extract Facebook Ad Library data: creatives, targeting & metrics. |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Does every video have a transcript?

No — only videos where TikTok generated captions from speech. Music or sound-effect videos return `available: false` with TikTok's reason. In a sample of 31 public videos, 13 had a transcript; coverage is much higher for talking-head, news and tutorial content.

### Does it translate transcripts?

No. It returns only caption tracks TikTok already published. If your `preferredLanguage` isn't available, you get the original track, and `transcript.language` says which one.

### Why use a residential proxy?

TikTok blocks datacenter traffic aggressively. The Actor detects TikTok's firewall challenge (which arrives as a normal-looking HTTP 200) and retries on a fresh session.

### What happens if a run is interrupted?

The next run with the same input picks up where it stopped — state is saved every 3 videos and on migration.

### How long are video links valid?

Direct MP4 URLs expire after a few hours; use `downloadVideo: true` for permanent links.

### Which errors are retried?

Firewall challenges, timeouts, rate limits (429) and server errors (5xx) are retried with back-off; not-found, private/restricted videos and invalid URLs fail immediately and are not charged.

### Is it legal to scrape TikTok?

The Actor extracts publicly available data without logging in or bypassing authentication. Comply with TikTok's terms, creators' rights and data-protection laws. This is not legal advice.

### Can I use it in Make, Zapier, n8n or my own code?

Yes — through Apify's integrations, or with the Apify API and client libraries.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — public videos, no login, no private content.
- **Rate limiting** — modest request rates with back-off.
- **Data protection** — no storage of personal information beyond your own dataset.
- **Commercial use** — suitable for research and analytics.
- No affiliation with or endorsement by TikTok or ByteDance is implied.

---

*TikTok Transcript & Video Scraper — by FlowExtract API. Turn any website into structured data.*
