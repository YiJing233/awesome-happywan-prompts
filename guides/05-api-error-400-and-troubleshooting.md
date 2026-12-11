# Guide 05 · HappyWan API HTTP 400 Troubleshooting & Debugging Checklist

When calling **HappyWan (Alibaba Wan 4.0)** programmatically through **Alibaba Cloud Model Studio (DashScope)**, **Higgsfield**, or third-party API wrappers, **HTTP 400 (Bad Request)** errors are almost always caused by strict payload validation rules, inaccessible media URLs, or cross-mode parameter clashes—not model downtime.

---

## 1. The 6 Most Common Causes of HappyWan HTTP 400 Errors

| # | Root Cause | Symptom / Typical Message | Exact Fix |
|---|---|---|---|
| **1** | **Passing empty arrays (`[]`) for unused slots** | `Invalid parameter value` / schema validation 400 on `audio_urls` or `video_urls` | **Omit unused media fields completely** from your JSON body instead of sending `audio_urls: []` or `reference_videos: []`. |
| **2** | **Mixing `Frames` and `References` parameters** | 400 conflict error when calling generation endpoint | Never send `first_frame_url` / `last_frame_url` alongside `reference_*` arrays in the same request. |
| **3** | **Cumulative reference video duration > 45s (or `duration: -1`)** | Request rejected before queueing | Keep total combined duration of all supplied reference videos **≤ 45 seconds**, and pass an explicit duration (`5`, `10`, `15`, `30`, `45`) rather than `-1` on endpoints that disallow auto-duration. |
| **4** | **Wrong DashScope / Model Studio endpoint domain** | Auth/route 400 or model-not-found on Alibaba Cloud | Use your workspace-specific MaaS domain (`https://{WorkspaceId}.{region}.maas.aliyuncs.com/...`) instead of a generic DashScope base URL. |
| **5** | **Unreachable or non-direct media URLs** | Fetch failure 400 on `video_url`, `image_url`, or `audio_url` | Host assets on a publicly readable CDN / OSS / R2 bucket with direct raw bytes (`MP4`, `JPG/PNG/WEBP`, `MP3/WAV`). Links to Google Drive viewers, Notion pages, or login-gated URLs fail immediately. |
| **6** | **Attaching images/audio to pure `Extend` calls** | Schema 400 on video extension | Pure `extend` accepts **1–10 source videos ONLY**; drop extra reference image/audio keys. |

---

## 2. Bad vs. Good JSON Payload Example

### ❌ Bad Payload (Triggers HTTP 400)
```json
{
  "model": "happywan-prime",
  "prompt": "Continue the anime scene...",
  "first_frame_url": "https://cdn.example.com/frame1.png",
  "reference_images": ["https://cdn.example.com/char1.png"],
  "audio_urls": [],
  "video_urls": ["https://drive.google.com/file/d/abc123/view"]
}
```
Why it fails:
1. Mixes `first_frame_url` (`Frames`) with `reference_images` (`References`).
2. Sends an empty array `audio_urls: []` instead of omitting the key.
3. Uses a Google Drive HTML viewer link instead of a direct `.mp4` URL.

### ✅ Good Payload (Clean References Pass)
```json
{
  "model": "happywan-prime",
  "prompt": "[00:00-00:15] Slow 35mm steadicam push-in on @Image1...",
  "duration": 15,
  "resolution": "480P",
  "generate_audio": true,
  "reference_images": [
    "https://cdn.example.com/assets/hero-turnaround.png"
  ]
}
```

---

## 3. 4-Step Fast Debugging Checklist

1. **Log the full JSON error response body** — DashScope and Higgsfield almost always name the exact offending field (`Field required`, `Invalid parameter value`, `Invalid media URL`).
2. **Test every media URL with `curl -I`** — verify `HTTP 200`, direct `Content-Type` (`video/mp4`, `image/png`, `audio/mpeg`, `audio/wav`), and zero HTML login redirects:
   ```bash
   curl -I "https://cdn.example.com/assets/voice.mp3"
   ```
3. **Strip down to minimal payload first** — send only `model`, `prompt`, `duration: 10`, `resolution: "480P"`, and 1 image; once `200 OK` returns, add `audio_urls`, multi-shot timestamps, and `1080P` incrementally.
4. **Check regional workspace domain** — verify your API key belongs to the exact `{WorkspaceId}.{region}.maas.aliyuncs.com` host you are calling.

---

## Related Guides & Tools
- [Guide 03 · 70-Reference Manifests & 4-Mode Pitfalls](03-70-reference-manifest-and-pitfalls.md)
- [HappyWan Prime vs Standard Tier Guide](https://tryhappywan.app/en/use-cases/happywan-prime-vs-standard)
- [Free 0–100 HappyWan Prompt Grader](https://happywanprompt.com/en/grader)
