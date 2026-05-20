[9gag Media Downloader](https://apify.com/easyapi/9gag-media-downloader?fpr=data)

Easily download media content (images and videos) from 9GAG posts. This Actor helps you extract and download high-quality media files from any 9GAG post URL.

## Features 🌟

- Extract high-quality images and videos from 9GAG posts
- Support for both single posts and batch processing
- Automatic quality selection (HD when available)
- Detailed metadata extraction (title, source, etc.)
- Fast and reliable processing
- Rate-limit friendly

## Input 📝

The Actor accepts the following input parameters:

- `links` (Required): Array of 9GAG post URLs to process

- Example: `["https://9gag.com/gag/a1mM17G"]`

## Output 📊

The Actor outputs JSON files containing:

- Original post URL
- Post title
- Media URLs (direct download links)
- Media type (image/video)
- Quality information
- Additional metadata

## Use Cases 💡

- Content curation and archiving
- Social media management
- Data analysis and research
- Media asset collection
- Content backup

## Limitations ⚠️

- Only processes public 9GAG posts
- Respects 9GAG's rate limits
- Some content might be region-restricted

## Tips 💪

- Use batch processing for multiple URLs
- Ensure URLs are valid 9GAG post links
- Allow sufficient run time for video processing

### Input Example

A full explanation of an input example in JSON.

```
{
    "links": [
        "https://9gag.com/gag/a1mM17G"
    ]
}
```

### Output sample

The results will be wrapped into a dataset which you can always find in the **Storage** tab. Here's an excerpt from the data you'd get if you apply the input parameters above:

And here is the same data but in JSON. You can choose in which format to download your data: JSON, JSONL, Excel spreadsheet, HTML table, CSV, or XML.

```
[
`    {
        "url": "https://9gag.com/gag/a1mM17G",
        "result": {
            "url": "https://9gag.com/gag/a1mM17G",
            "source": "ninegag",
            "title": "<3",
            "thumbnail": "http://images-cdn.9gag.com/photo/a1mM17G_ogimage.jpg",
            "medias": [
                {
                    "url": "http://images-cdn.9gag.com/photo/a1mM17G_ogimage.jpg",
                    "quality": "HD",
                    "extension": "jpg",
                    "type": "image"
                }
            ],
            "type": "single",
            "error": false,
            "time_end": 137
        }
    }`
]
```

## Related Actors

- 🎥 [TikTok Video Downloader](https://apify.com/easyapi/tiktok-video-downloader) - Download TikTok videos without watermarks in high quality
- 🎥 [YouTube Video and MP3 Downloader](https://apify.com/easyapi/youtube-video-and-mp3-downloader) - Download high-quality videos and audio from YouTube
- 📥 [All-in-One Media Downloader](https://apify.com/easyapi/all-in-one-media-downloader) - Download videos, images, or audio from multiple platforms
- 🎥 [Facebook Video Download](https://apify.com/easyapi/facebook-video-download) - Download Facebook videos in HD quality up to 4K resolution
- 🎥 [Twitter/X Video Downloader](https://apify.com/easyapi/twitter-x-video-downloader) - Download high-quality videos from Twitter/X
- 🎥 [Instagram Videos Downloader](https://apify.com/easyapi/instagram-videos-downloader) - Download videos from Instagram posts, reels, and stories
- 🎥 [Reddit Media Downloader](https://apify.com/easyapi/reddit-media-downloader) - Download high-quality videos, GIFs, and images from Reddit posts
- 📥 [Telegram Media Downloader](https://apify.com/easyapi/telegram-media-downloader) - Extract videos, photos, and media content from Telegram posts
- 🎥 [DailyMotion Video Downloader](https://apify.com/easyapi/dailymotion-video-downloader) - Extract and download videos from DailyMotion
- 🎥 [Vimeo Video Downloader](https://apify.com/easyapi/vimeo-video-downloader) - Download Vimeo videos in multiple quality options
- 🎥 [Streamable Video Downloader](https://apify.com/easyapi/streamable-video-downloader) - Extract and download videos from Streamable.com
- 📸 [Pinterest Image Downloader](https://apify.com/easyapi/pinterest-image-downloader) - Download high-quality images from Pinterest
- 🎥 [Snapchat Video Downloader](https://apify.com/easyapi/snapchat-video-downloader) - Download videos from Snapchat stories and posts
- 🎥 [Rumble Video Downloader](https://apify.com/easyapi/rumble-video-downloader) - Extract and download videos from Rumble.com
- 🎥 [ESPN Video Downloader](https://apify.com/easyapi/espn-video-downloader) - Extract and download ESPN videos with ease
- 🎥 [CapCut Video Downloader](https://apify.com/easyapi/capcut-video-downloader) - Download CapCut videos in multiple quality options
- 📥 [Tumblr Media Downloader](https://apify.com/easyapi/tumblr-media-downloader) - Extract and download high-quality images and videos from Tumblr posts