This privacy policy explains how QuietSignals ("we", "the app") accesses, uses, and stores
data obtained through Google APIs when publishing and analyzing content on the QuietSignals
YouTube channel.

### 1. What this application does

QuietSignals is a personal, single-operator content pipeline that automatically generates,
renders, and uploads short-form educational videos to a single YouTube channel
(https://www.youtube.com/@QuietSignals32), and reads back that channel's own YouTube
Analytics data to evaluate video performance. It is not a public-facing product — it has no
other users besides its own operator, and it does not process data belonging to anyone other
than the channel owner.

### 2. Google user data we access

Through Google OAuth, this application requests the following scopes:

- `youtube.upload` — to upload video files to the QuietSignals channel.
- `youtube.readonly` — to read basic metadata about the channel's own uploaded videos.
- `yt-analytics.readonly` — to read the channel's own YouTube Analytics data (views, average
  view duration/percentage, retention curve, traffic sources) for videos already published on
  the channel.

We do **not** request access to any other Google account data (Gmail, Drive, Contacts, etc.),
and we do not access any YouTube channel other than QuietSignals itself.

### 3. How this data is used

- Video files and their metadata (title, description, tags) are uploaded to YouTube via the
  YouTube Data API, exactly as a human operator would do manually through YouTube Studio.
- Analytics data (views, retention, traffic sources) is read back periodically (a few days
  after each upload) and stored locally, associated with the corresponding video, purely to
  evaluate which past scripts/edits performed well and to inform future video creation.

### 4. Where this data is stored

- OAuth tokens are stored **locally only**, on the operator's own machine
  (`config/youtube_token.json`), and are never transmitted to any third party or server other
  than Google's own APIs.
- Analytics data pulled from YouTube is stored **locally only**, in plain JSON files alongside
  each video's script data, on the operator's own machine.
- No data collected through these scopes is sold, shared, published, or made available to any
  third party, advertiser, or other service.

### 5. Data retention and deletion

Locally stored tokens and analytics data are kept indefinitely for the operator's own
recordkeeping, and can be deleted at any time by deleting the corresponding local files. Since
this data never leaves the operator's own machine (other than the direct API calls to Google
itself), there is no third-party copy to separately delete.

### 6. Third parties

This application does not share, sell, or transmit any Google user data to any third party.
The only external services contacted, besides Google's own APIs, are stock-footage/music
providers (Pexels, Pixabay, Wikimedia Commons) and AI text-generation providers (Groq, local
Ollama) used to *create* video content — none of these services receive any Google account
data; they only receive generic search terms and text prompts unrelated to the YouTube account.

### 7. Contact

Questions about this policy or about data this application accesses can be sent to:
**mehmetcvkbs2@gmail.com**

Last updated: 2026-08-20
