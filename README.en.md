# Douyin Account Ops Skill

[中文](README.md) | English

Life has its moments of anxiety, confusion, and restlessness. In those moments, all a person wants is to be left alone. But as long as we are not dead, the Douyin spark streak must not break.

So I built this skill to check on our close Douyin friends every day and keep the spark alive intelligently, so nobody gets mad at us.

## Use case

When you need to keep a Douyin spark streak going.

## Who is this for

Adults aged 3 to 5, people whose brains frequently go offline, and anyone with a fading memory.

## When to deploy

Not during work hours. Deploying this thing during your vacation automatically enrolls you in the target audience above.

## Limitations

This is an unofficial skill. Do not increase the auto-check frequency; that is how accounts get banned. It only replies to friends with an active spark. Groups, non-spark friends, and all other messages are ignored.

## How it works

It runs twice a day on a schedule. For each new message from a spark friend, it replies briefly, with an emoji, in a human tone, based on what they actually sent. If they share a video, it replies to the video itself. Anything serious, like money or meeting up, is never auto-replied and is left for the account owner.

If you are new to agents and have decided to install this skill, congratulations: you are about to waste a few minutes of your life.

## A word from the author

First of all, Happy New Year. In the coming 2027, AI-driven cybersecurity risks will sweep the globe: while striking at traditional financial security, they may also accelerate the growth of China's cybersecurity industry. China's continued economic downturn may already be unavoidable, and it will drag other economies down with it. Geopolitical friction will keep heating up; in the age of AI, deglobalization will move even faster, and the wealth gap will keep widening.

Faced with all of this, my agents and I will become ever more "human-like." And to everyone else: don't die. Just stay alive somehow.

---

## Features

- QR-code login to Douyin Creator Center; reads account overview, 7-day and 30-day analytics, and audience profile
- Summarizes unread DMs, drafts replies in the account owner's voice, sends them one by one after approval, and confirms delivery
- Spark-friend auto-reply: only friends with an active spark, one emoji plus a short reply; replies to shared-video content; sensitive messages are escalated to the owner
- Full confirmation of video, cover, caption, and hashtags before publishing

## Boundaries

- No fake engagement: no bought followers, likes, comments, or views; no bulk auto-liking, following, or DMing strangers
- Never asks for account passwords or SMS codes; login is QR-code only
- Except for the pre-authorized spark-friend auto-reply, every send and post needs the account owner's approval

## Usage

Put `SKILL.md` and `skill.yaml` in your agent's skills directory (for Muse: `~/workspace/custom-skills/douyin_account_ops/`), then tell your agent to check your Douyin analytics or reply to your Douyin messages. The first run requires scanning a QR code in the browser to log in.

## Notes

- Douyin offers no official API for personal accounts, so this skill operates through the web version; when the login session expires, scan again
- Keep the auto-reply frequency low to avoid triggering platform risk controls; account safety is the user's responsibility
- This project is not affiliated with Douyin or ByteDance

## License

MIT
