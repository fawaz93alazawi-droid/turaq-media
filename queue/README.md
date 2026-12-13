# Publishing queue

One file per day: queue/YYYY-MM-DD.json (Baghdad date). A file exists only for approved content.
Keys (all optional): story_am, post_1300, post_1700, post_2100, story_pm.
- post_*: {"urls": [public jpeg urls, 1 = single image, 2-10 = carousel], "caption": "...", "platforms": "both" | "ig" | "fb"}
  Rule: at most ONE post per day with platforms "both" (Facebook = 1 post/day); the rest "ig".
- story_*: {"images": [public jpeg urls, posted as stories in order]}
