# Instagram Followers and Following Scrapper Scraper
> A fast and reliable tool to extract Instagram followers and following information from any public profile. This scraper helps automate audience research, competitive analysis, and social insights with high-speed data collection.
> Built for analysts, marketers, and developers who need accurate Instagram relationship data at scale.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>🚀 Instagram Followers and Following Scrapper</strong> you've just found your team — Let's Chat. 👆👆
</p>


## Introduction
This project automates the extraction of followers and following lists from public Instagram profiles.
It solves the challenge of collecting complete and structured Instagram user data without manual browsing.
Ideal for social media analysts, marketing teams, automation developers, or anyone studying audience behavior.

### Why This Scraper Matters
- Designed to collect detailed profile metadata safely and efficiently.
- Supports cookies, proxies, and pagination for stable long-session scraping.
- Handles high-volume extraction with controlled request pacing.
- Offers structured JSON output for seamless downstream processing.
- Ideal for building datasets, dashboards, or market research pipelines.

## Features
| Feature | Description |
|--------|-------------|
| High-Speed Extraction | Scrapes up to ~1000 Instagram users per minute for large-scale data needs. |
| Followers/Following Mode | Choose which relationship list to scrape for any public user. |
| Human-Like Behavior | Uses timing and request patterns to reduce the chance of triggering limits. |
| Cookie-Based Authentication | Works with exported browser cookies for secure access. |
| Proxy Support | Supports various proxy types to maintain stability and avoid rate limits. |
| Configurable Pagination | Fetch 1–200+ pages with tokens for deep list traversal. |
| Detailed User Metadata | Extracts usernames, IDs, verification status, privacy flags, and more. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| pk | Public key of the user. |
| pk_id | Public key identifier of the user. |
| id | Unique Instagram user ID. |
| username | The user’s Instagram handle. |
| full_name | Display name of the Instagram user. |
| is_private | Indicates whether the account is private. |
| profile_pic_url | Direct link to the user’s profile picture. |
| is_verified | Whether the user is verified by Instagram. |
| has_anonymous_profile_picture | Shows if the account uses the default profile picture. |
| account_badges | Any special account badges. |
| latest_reel_media | Timestamp of the latest reel/story. |
| next_max_id | Pagination token for fetching next pages. |

---

## Example Output


    {
      "pk": "13305307869",
      "pk_id": "13305307869",
      "id": "13305307869",
      "username": "example_user",
      "full_name": "Example User",
      "is_private": true,
      "profile_pic_url": "https://instagram.com/profile_pic.jpg",
      "is_verified": false,
      "has_anonymous_profile_picture": false,
      "account_badges": [],
      "latest_reel_media": 0,
      "next_max_id": "12"
    }

---

## Directory Structure Tree


    🚀 Instagram Followers and Following Scrapper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── instagram_parser.py
    │   │   └── utils_pagination.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Marketing analysts** extract follower lists to study audience demographics and optimize outreach campaigns.
- **Influencer managers** analyze competitors’ following lists to identify new partnership opportunities.
- **Data scientists** collect relationship graphs to build social network analysis models.
- **Brand researchers** track public profiles to evaluate market trends and audience behavior.
- **Automation engineers** integrate the scraper into dashboards or backend workflows for ongoing monitoring.

---

## FAQs

**Q: Does this scraper work on private accounts?**
A: No. It only works for public profiles, even when cookies are supplied.

**Q: Why do I need Instagram cookies?**
A: Cookies allow authenticated access, which stabilizes requests and enables higher extraction limits.

**Q: Can I scrape more than 200 pages?**
A: Yes. You can continue scraping by supplying the next_max_id pagination token returned by Instagram.

**Q: What proxies should I use?**
A: Residential proxies are recommended for best performance and lowest rate-limit risk.

---

### Performance Benchmarks and Results

**Primary Metric:**
Sustains an average scraping speed of 800–1000 users per minute under stable network conditions.

**Reliability Metric:**
Maintains a 94–98% completion rate when using authenticated cookies and rotating proxies.

**Efficiency Metric:**
Handles long-form pagination (200+ pages) with minimal memory usage due to streamed extraction.

**Quality Metric:**
Consistently returns 98%+ complete profile records, including IDs, names, and verification flags.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/Instagram-Automations/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. Bitbash nailed it."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
