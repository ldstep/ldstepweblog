---
title: Notes
layout: layouts/base.njk
permalink: /notes/
eleventyNavigation:
   key: "Notes"
   order: 3
---

# Notes

*Notes are shorter random posts, kinda like a microblog. They have [their own RSS feed](https://ldstephens.net/notes-feed.xml).*

---

December 26, 2026, at 10:24:53 AM

I use Alfred for search. I wanted to be able to look for notes in Apple Notes, tasks in Things, and documents in DEVONthink without opening each app and then clicking in its search box.

The ones in the Alfred Gallery were more complicated than I needed. They did a lot more than just search, and all I wanted was a quick way to find something in the app. So I created my own with a few Python scripts. All they do is search the contents of the specific app.

---

December 17, 2026, at 9:19:46 AM

After the macOS 27.3 update, opening Firefox installed a new version, started a fresh profile, and moved my old one to `Desktop/Old Firefox Data`. Extensions and settings looked gone because they were in the old profile.

- Fix: Found the old profile (`lyx93664.default-release`) inside that Desktop folder, copied it to `~/Library/Application Support/Firefox/Profiles/`, and registered it in `about:profiles` as the default profile ("Main"). Everything came back.
- Cleanup: Removed the extra empty profiles I'd created while troubleshooting. Only "Main" remains.
- To do: Keep the Desktop "Old Firefox Data" folder for about a week as a backup, then delete it.

---

December 5, 2026, at 9:46:24 AM

For a very long time, I've used Things as my task manager. Several weeks ago, I decided to switch to Apple's built-in apps instead of third-party apps because of their integration with Siri AI. Since then, I've been using Reminders as my task manager.

Recently, I've been using GoodTask with Reminders. I own the iOS app and have been using the Mac trial version. Now that the 14-day trial has expired, I'd need to purchase the app to keep using GoodTask on my MacBook Pro. There's a lot I like about GoodTask, but I really don't want to spend $40 on the Mac app, so for now, I'm going to stick with Reminders on all my devices.

---

December 1, 2026, at 3:01:53 PM

The best apps are the apps you know best. For me, one of those apps is Drafts. It was one of the first apps I installed on my iPhone, years before it was available on the Mac.

I know it inside and out. I've built up a collection of actions that automate the way I work with text. I capture something, work with it, and send it wherever it needs to go.

---

November 24, 2026, at 11:57:37 AM

[Hello, Bear Web!](https://blog.bear.app/2026/11/hello-bear-web/)

> Today, we’re happy to announce that Bear is now on the web!
>
> […]
>
> Bear Web is included with Bear Pro subscriptions that start on or after November 24, 2026. If you subscribed before then, you can [upgrade](https://blog.bear.app/2026/11/bear-web-is-almost-here-and-bear-pro-is-getting-a-new-price/) from the Bear Pro panel in the app.

The Bear web app was officially released today. It comes with a new Pro plan that costs $39.99 per year. Existing Pro users like myself have to upgrade to the new plan to get access to the web app. Apple refunds the unused portion of the current subscription.

I don't see a need for the web app, so I'll be sticking with my existing $29.99 per year plan.

---

November 16, 2026, at 2:01:28 PM

This morning I needed to look up a PDF file and noticed that the default app for opening PDFs had been switched from Preview to Chrome. Apparently, when I installed Chrome a while back, it changed the default without my realizing it. What the fuck!

I switched the default app back to Preview, but the PDF icons were still showing Chrome. With a little help from Claude, I was able to get the icons back to their proper appearance.

---

November 13, 2026, at 4:31:45 PM

I’ve been testing the Gemini subscription, but today I canceled it and removed the app from my devices. I've realized I don’t need a paid AI subscription: the free tiers of ChatGPT and Claude meet my needs, and the Bear MCP server I’ve found so handy works with both.

I also tried to get the Bear MCP server working in Gemini, with Gemini’s help. In the end, it gave up and admitted it wasn’t possible.

---

November 6, 2026, at 4:25:44 PM

I've been waiting for the iPad Mini with OLED display, and it's finally here. This morning, I traded in my M2 Air for one.

---

November 3, 2026, at 9:41:59 AM

Just discovered that Bear now has a [Beta web app](https://web.bear.app). It's not something that I would use, but it's great for those who access their notes, journal and writing on a platform other than Apple. 

[Bear Web Public Beta – You are invited! – Bear](https://blog.bear.app/2025/07/bear-web-public-beta-you-are-invited/)

---

October 26, 2026, at 1:30:27 PM

[Some iPhone Duo displays are cracking, seemingly all in the same way](https://9to5mac.com/2026/10/25/iphone-duo-displays-cracking/)

> Following the iPhone Duo launch on Friday, a number of owners are reporting that their inner screens have cracked and broken on their own.

Nothing says 'buy me' like a screen that cracks before you've had a chance to drop it.

---

October 24, 2026, at 11:26:41 AM

**The Safe Internet Is Shrinking**

> Other advice I heard: Don’t host your own email client instead of Gmail. Don’t host your own file system at home instead of using the cloud. Google and Dropbox have the resources to defend against an onslaught of AI hacks, and you don’t.

[Matteo Wong, The Atlantic](https://www.theatlantic.com/technology/2026/10/the-safe-internet-is-shrinking/689130/?lctg=66bc1282f352f26ce107bd7c)

---

October 21, 2026, at 4:53:28 PM

**Node.js security update (Oct 21, 2026)**

- Node.js released security patches for the 22.x, 24.x, and 26.x lines. Patched versions are 22.23.4, 24.22.1, and 26.12.1.
- The fixes cover four high-severity issues: a Brotli decoder remote code execution bug, two TLS hostname-validation bypasses, and a `dns.resolve` bug. There are also several medium and low issues.
- Risk to my blog is low. It's a static 11ty site, so Node only runs at build time and nothing on the live site depends on it.
- I updated local Node from v22.14.0 to v22.23.4 using the nodejs.org installer, and `npm start` works.

---

October 15, 2026, at 3:58:51 PM

Spent the afternoon cleaning up duplicates from moving my notes into Bear. Several notes were copied during the migration, so I had Claude compare each pair using the Bear MCP and move the duplicates to the trash, keeping the originals.

---

October 11, 2026, at 4:14:26 PM

This afternoon, I spent some time weighing Alfred Workflows against Keyboard Maestro for automations on my MacBook. I settled on Keyboard Maestro, it handles things Alfred can't.

---

October 7, 2026, at 9:35:20 AM

I've been listening to podcasts with AI experts and reading a lot about AI safety. I don't think it will kill us. I think it's more likely to go rogue, we'll lose control, and the result will be a catastrophe that could cost lives.

---

September 30, 2026, at 10:07:31 AM

> My rule now is that unless you're providing me with infrastructure, storage, or some other service that has ongoing costs for you, I'm not paying a subscription fee. An app that I download once and then just does what it does, all by itself, should not require a monthly payment from me.

[Jack Baty](https://baty.net/journal/28Sep26/)

---

September 19, 2026, at 9:33:50 AM

I wonder if AI could eventually go rogue, get on the internet, and take control of it entirely?  

[Researchers used Claude to hack OpenAI](https://arstechnica.com/ai/2026/09/researchers-used-claude-to-hack-openai/)  
  
> Anthropic said it shared the data to help the public “understand how close the world is to reaching recursive self-improvement,” the point at which AI can train and improve itself or new models.  
>   
> This threshold is at the heart of concerns that AI systems will become more difficult to oversee, leading to a loss of human control.  

---

September 16, 2026, at 1:34:27 PM

Trying out Spotlight instead of Alfred, mostly because of how Siri AI is baked into it in macOS 27. Turns out I can do almost everything in Spotlight that I used to rely on Alfred for. My automations all live in Keyboard Maestro anyway, so no worries there. Early days still — we'll see how it goes.

---

September 12, 2026, at 2:53:26 PM

Today I created a custom Published action for Dropzone 5 to simplify moving finished Markdown files into my Published folder.

The action reads the first line of the markdown file and uses it as the filename, removing the markdown heading characters. It adds the current date to the beginning of the filename and preserves the `.md` extension. For example:

```text
# Brain Fart
```

becomes:

```text
2026-09-12_Brain Fart.md
```

The file is then moved automatically to my `iCloud Drive/Writing/Published` folder. The action also checks for an existing file with the same name so it won't accidentally overwrite something already published. I created the action using Dropzone's Develop Action and a Python script.

Now I can drag a finished markdown file onto Published in Dropzone, and it is renamed and moved to the proper folder automatically.

---

September 8, 2026, at 12:18:16 PM

I have 54 shortcuts in the Shortcuts app on my iPhone, but I only use a handful of them. When I search for a shortcut in Spotlight, the results are cluttered with shortcuts I rarely use.

To keep an unused shortcut out of Spotlight, long press it, select Details, and turn off Show in Search.

---

September 3, 2026, at 2:44:40 PM

PopClip Tip: Hold Shift to Copy

> Here is a quick tip about something very useful that I don’t think many users know about.
> 
> *Whenever you use an action that replaces text, you can always hold Shift to make PopClip copy that text instead.*

This works for all actions and extensions including convert markdown to html extension. 

[Nick](https://forum.popclip.app/t/popclip-tip-hold-shift-to-copy/2719)

---

August 29, 2026, at 4:47:21 PM

I don't listen to a lot of music, but since cutting back on podcasts, I've had nothing to listen to some days while walking, so I've started listening to music.

When I launch the Music app, it keeps offering me a 90-day free trial. I think that was an offer from when I bought my new MacBook Pro. So today, I clicked the button to subscribe to the 90-day free trial.

---

August 21, 2026, at 3:36:33 PM

This afternoon, I worked with ChatGPT to create simple Alfred search workflows for Things, Notes, and Devonthink. This allowed me to eliminate more complex workflows from the Alfred Workflow Gallery that offered many features I didn't need.

---

August 20, 2026, at 8:48:24 AM

I spent about 3 hours testing Raycast version 2 yesterday. 

Here's what I found with version 2. First, it is dramatically improved over version 1. In my opinion, it isn't better than Alfred, but it's certainly equal to it now. I was able to replicate all but one thing I do in Alfred in Raycast, including my self-built workflows. Raycast has no equal to the Web Search > URLs History.

I'm sticking with Alfred because I see no reason to switch, and I don't want to spend the time rebuilding my workflow in Raycast. But if I were new to launchers, I would definitely choose Raycast. I could replicate everything in Raycast using the free version where in Alfred it requires the Power Pack.

---

August 19, 2026, at 4:12:09 PM

I was thinking about version 2 of Raycast today and want to take it for a test drive. I've been testing it out now for a couple of hours, and it's vastly improved over version 1. 

---

August 19, 2026, at 9:36:44 AM

I did something really stupid yesterday. I changed the trigger on a script from a hotkey to a string.

I realized today, when I tried to run a script that failed, that I had used that hotkey in the script I was trying to run.

I added a hotkey trigger back to the script that I had changed to a string, and now the script that failed works.

---

August 18, 2026, at 7:05:18 PM

> That’s changing now, as Claude can now reply to an email, sending that email without your input and on your behalf. You still have to ask Claude to perform the action, but asking the AI to reply to an email can just send the response sight-unseen.[…] You get to pick whether or not Claude needs approval before hitting send on an email, but it’s a big step forward for what the assistant can do on your behalf in the context of Gmail.

[9to5 Google](https://9to5google.com/2026/08/18/claude-can-now-send-emails-in-gmail-even-without-your-approval/)

---

August 17, 2026, at 9:50:26 AM

I've been reading RSS in NetNewsWire rather than GoodLinks for the last several months. This morning I started using GoodLinks again and noticed something.

When I read there, I tend to highlight things I want to think about later or maybe write about in my blog or journal. I don't seem to do that when I'm reading in NetNewsWire.

---

August 14, 2026, at 3:05:57 PM

When I write notes entries for my site in MarkEdit, I have to manually update `notes-feed.xml`. The content block needs to be HTML, so I need to convert the Markdown I've written to HTML. Here's how I automated that:

Converts the current MarkEdit document to HTML and copies it to the clipboard, using Marked 2 as the conversion engine.

Flow:

1. Activate MarkEdit and send ⌥⌘P to open the document's preview in Marked 2.
2. Activate Marked 2 and send ⇧⌘C to copy the rendered HTML source.
3. Send ⌘W to close the Marked 2 preview window.
4. Activate MarkEdit and send ⌘V to paste the HTML back in.

Built as a single AppleScript ("Execute AppleScript" action in Keyboard Maestro), using System Events keystroke calls.

---

August 14, 2026, at 11:49:03 AM

RIP Claude

[Michael Lopp](https://randsinrepose.com/archives/rip-claude/)

> When Anthropic announced they were going to do “text and image” watermarking, my eyebrow was raised. When humans I trusted began to analyze the announcement, both eyebrows went up. This morning, as I’ve done my own research, I’m furious.[…] This is what I am doing:[…] Researching migrating off Claude for all writing-related work. Stay tuned.[…] My writing is my work, and Anthropic’s current strategy is aggressively writer-hostile.

[John Gruber](https://daringfireball.net/linked/2026/08/11/anthropic-claude-watermarks)

> I have never been happier that I’ve never actually used Claude for anything.

---

August 10, 2026, at 9:11:15 AM

It's been a couple of weeks since I stopped using Drafts. I thought that I would miss it, but I haven't.

---

August 6, 2026, at 4:41:58 PM

> Microsoft researchers are urging travelers to assume that public and guest wireless networks at hotels, conference centers, and airports are untrustworthy. Whenever possible, users should rely on private connections, such as mobile hotspots and cellular data, instead of logging onto public wifi.

This is good advice for everyone, not just travelers. 

[Source](https://lifehacker.com/tech/heres-why-microsoft-is-encouraging-users-to-stay-off-public-wifi-networks)

---

July 29, 2026, at 5:34:15 PM

A brief DNS mention on Mac Geek Gab 1152 got me checking my MacBook Pro's network settings. Sure enough, it was set to Verizon an oversight from when we switched ISPs over a year ago. I cleared it out and switched back to Cloudflare ‭1.1.1.1.

---

July 24, 2026, at 5:11:18 PM

I spent part of the day testing [Open Minis](https://www.macstories.net/reviews/open-minis-is-the-ios-agent-i-wish-siri-ai-could-be/) on my iPad with a Gemini API key. It was less about the app itself and more about figuring out where agentic interfaces and local models actually fit into my routine.

Open Minis relies on system-level hooks for Apple Reminders, Calendar, and HealthKit, plus an Alpine Linux sandbox for local scripting and background browsing. But my daily workflow runs on single-purpose apps Things for tasks, Drafts for writing, Gmail and Google Calendar. System-level integrations lose their value when data lives elsewhere.

That led back to a recurring conclusion about local LLMs. Running small open-weight models remains impractical.

Gemini's Workspace extensions, tested directly in app, are a better fit pulling up upcoming haircut appointments, reading recent inbox notices, adding a quick afternoon reminder small logistical tasks handled without setup friction.

---

July 21, 2026, at 3:00:39 PM

I get bored using Drafts and need a change once in a while. A lot of the time when that happens I'll switch to iA Writer until something ticks me off. Then I switch back to Drafts and delete iA Writer, convinced I'm done with it.

Yesterday was one of those days. I was bored with Drafts and re-installed iA Writer, and I'm still using it today. Next time something bugs me about it, I should just put it away instead of uninstalling it. Sooner or later I'll want to use it again.

---

July 21, 2026, at 9:09:24 AM

> CNBC’s Jim Cramer [says](https://www.cnbc.com/2026/07/20/jim-cramer-look-beyond-tech-ai-uncertainty.html) the AI trade has become too unpredictable, making this a better time to put new money into high-quality companies outside of technology.

---

July 13, 2026, at 4:54:11 PM

Back to Things. I find the overall experience of using Things much more fluid than Todoist.

---

July 11, 2026, at 9:49:42 AM

[Maestral](https://github.com/samschott/maestral) the light-weight and open-source Dropbox client for macOS and Linux.

> As of 2026-07-28, this project is archived. It's been a fun challenge to develop a syncing client, but unfortunately, I find too little time to invest in Maestral these days. I've also moved away from using Dropbox myself.
> 
> Maestral will still remain usable in the medium term, but will no longer be actively maintained or receive updates.

Didn't use it all that much, but sorry to see it go. 
 
---

June 30, 2026, at 11:01:54 AM

Google just released Edge Gallery for Mac and iPhone, which got me looking into local LLMs: Edge Gallery, OpenAI Codex, and Claude Cowork. The only one I've actually installed is Edge Gallery on my iPhone, which is free to use. Cowork requires a paid account I don't have, and Codex works with free accounts but is limited. For my use case, I haven't seen a compelling reason to use a local model other than privacy.

I've used Edge Gallery for a few conversations about medical questions; things I thought were better kept private. At this point, I think I'll stick with cloud models, with Edge Gallery as the exception.

---

June 28, 2026, at 10:42:40 AM

> Perhaps the most visible impact of the AI industry right now is that consumer electronics are getting more expensive. Price hikes are happening left and right and, while smartphones have been mostly spared so far, that no longer feels sustainable, and you can blame AI for it.

I'm all set:

- M4 MacBook Pro
- iPhone 15 Pro Max
- M2 iPad Air
- Kindle Paperwhite

I won't be buying any new hardware for the foreseeable future. 

[Source](https://9to5google.com/2026/06/28/tech-price-hikes/)

---

June 23, 2026, at 11:23:36 AM

I'm sick with some kind of bug, and it's raining, so I'm stuck inside today. Because of that, I decided to watch videos about Markdown editors on YouTube. That usually leads to me downloading and trying one of the mentioned apps.  

But not today.  

It only cemented my use of Drafts. 

---

June 20, 2026, at 9:14:51 AM

> What I've started doing instead is to use DDG for simple queries that I can quickly and easily get the answer to. For anything more complex, I go to my LLM of choice (currently Gemini) and I ask the question there.
> 
> This is because it saves me a tonne of time sifting through all the SEO crap, and I can ask follow up questions too. Win/win.

[Kev Quirk](https://kevquirk.com/search-is-broken)

This is the exact method I use for searching. The only difference is that I use Google for simple queries and Gemini for everything else.

---

June 18, 2026, at 9:38:16 AM

I'm writing this workflow down to commit to it. This sets it's in stone so I'll stop messing with it.

Drafts is where I capture, write blog posts, journal entries, and notes. It's all temporary; nothing lives in the system long-term. Everything gets processed with an action and can be trashed.

MarkEdit is where I work with markdown files. Marked 2 is my markdown viewer.

BBEdit is my code editor where I manage my 11ty blog and write scripts.

---

June 17, 2026, at 12:20:46 PM

I installed [Google AI Edge Gallery](https://developers.google.com/edge/gallery) on my iPhone. I'm not entirely sure how useful it'll be yet, but it works as expected.

My experience on the MacBook Pro was a different story. It was a disappointment. Several features failed to work, and the app kept freezing, forcing me to force quit.

I uninstalled it for now. I still love the idea of local AI, so I'll probably give it another shot down the road once it gets some updates.

---

June 15, 2026, at 4:18:56 PM

This morning, I was wondering why I don't use BBEdit for more than managing this blog and working with scripts. I concluded that one of the reasons is the limited number of available themes; by default, there are none that I particularly like. Looking for something to do this morning, I asked Gemini if it could create BBEdit themes for me, and the answer was yes. So now I have Nord and Everforest dark themes. I plan to tweak them a little, but it's a good start.

---

June 14, 2026, at 5:17:31 PM

This is a test of the Notes RSS feed. 

---

June 10, 2026, at 4:49:50 PM

Didn't have much time for computing today. Did the yard work, which takes the better part of a day. Also made a trip to the recycling center with my next-door neighbor Stash to dump the remaining branches that broke off the trees from the last thunderstorm. And, it looks like we're in for another thunderstorm this evening. The thunderstorms we get are always preceded by a front with really strong winds, which is when we get the tree damage. Fingers crossed that we avoid any damage this evening.

---

June 9, 2026, at 10:10:27 AM

A few bloggers I follow write about using Emacs. That makes me Emacs curious, but I've never taken the dive — although I have watched a few beginner videos. After watching, I come away thinking it's just too fucking confusing. Sure, it might be a good way to exercise my brain. But I don't see myself doing it.

---

June 6, 2026, at 11:03:27 AM

I'm experimenting with Google's [AI Edge Gallery](https://developers.google.com/edge/gallery) and [AI Edge Eloquent](https://developers.google.com/edge/eloquent) to assess their utility. Both are running on my iPhone for now.

---

June 5, 2026, at 2:50:17 PM

> Write to understand things, not to perform for attention; choose clarity and depth over noise and speed every time.
> 
> […] 
> 
> Don’t get distracted by numbers or metrics, focus instead on whether something you’ve written connects with someone, even if that connection is a quiet one.

[Gordon McLean](https://www.gordonmclean.co.uk/2026/04/28/the-bloggers-manifesto/)

---

June 3, 2026, at 10:53:37 AM

I figured out why Fastmail forwarding appeared not to be working. I was sending the test email from the same account the forward was going to. Evidently, when you do that, it doesn't trigger a forward. I'm not getting a lot of email through Fastmail now, but I did get one this morning, and the forwarding worked as expected. 

---

June 2, 2026, at 5:46:50 PM

The [migration](https://ldstephens.net/posts/why-i-moved-back-to-gmail-from-fastmail/) from Fastmail to Gmail is complete. Now the only email going to Fastmail consists of a few stragglers and some junk. Therefore, I set a rule in Fastmail to forward all mail to my Gmail. I followed Fastmail's support instructions, but it's not forwarding. I'll spend some time tomorrow to see if I can figure it out. 

---
June 1, 2026, at 9:26:27 AM

I've been flip-flopping text editors so frequently lately that I'm not sure which one I'm actually using on any given day. Whichever one I use, there's always something about it that I don't like and can't change. A couple of days ago, I decided to add iA Writer to the mix again. This morning I wanted to change the line height and paragraph spacing. Well, guess what. There is no option to change it.

Which brings me back to where I always end up: Drafts. That's where I am this morning.

---

May 19, 2026, at 4:13:35 PM

I'm very pleased with my move to Todoist for tasks. My needs are very simple and the free version meets all my requirements. I haven't missed Things in the least. 

---

May 17, 2026, at 4:52:31 PM

I got interested in Bear again today. I really like the UI and how it handles long-term storage for my blog, journal, daily notes, and general notes. I can pair it with Drafts for capture, using a few simple actions to move things in cleanly.

I have three Drafts actions that make this easy: Append Monthly Journal, Append Daily Note, and Send to Bear. It keeps the flow simple and lets each tool do what it's good at.

This also means I'm moving away from Markdown files as the default system. If I need to, I can always export Markdown back out of Bear.

Drafts remains my central hub for capture since I also have actions that send tasks into Todoist.
 
---

May 13, 2026, at 8:51:44 AM

I'm contemplating migrating my task manager to the free version of Todoist. I'm [speculating](https://www.youtube.com/watch?v=RDVUFRUfYxs) that Things 4 may be released soon, and I'm hesitant to pay an upgrade fee for three devices or a subscription if they adopt that model. Additionally, Todoist currently offers more features. 

---

May 10, 2026, at 3:45:02 PM

Meta Is Dying. It’s About Time.

> But they are, as the kids say, peak cringe. Many teenagers wouldn’t be caught dead with an AOL account, a Yahoo email address — or a Facebook profile.[…] The more users quit, and the more corroded Meta’s apps grow, the faster we can all log off and close this chapter of the social media revolution forever.

👏👏👏

[Julia Angwin](https://www.nytimes.com/2026/05/08/opinion/meta-facebook-zuckerberg.html?unlocked_article_code=1.hVA.mJJm.ImZ2WhQ3Fmvw&smid=url-share)

I can proudly say that I've never had a Facebook, Instagram, or WhatsApp account. 

---

May 1, 2026, at 10:47:52 AM

My Bear Notes experiment is moving along nicely, though I was tempted to pull Drafts back into the mix this morning. The only thing still rattling around in my head is the app-vs-database question whether I want my notes living in a proprietary store rather than plain markdown files. I think I can get past it. Bear's export options are solid if I ever want out.

---

April 29, 2026, at 4:25:58 PM

This morning I'm experimenting with [Bear](https://bear.app/) again. I love the UI and the way everything is organized in the sidebar with tags. I'm considering it as a replacement for Drafts. My issue with Drafts is how cluttered the UI feels, particularly on the Mac. On top of that, I find the iOS 26 version less efficient than the old one — everything requires more taps. 

With the macOS 26 Apple Notes app using markdown export, I was able to export all the notes and import them to Bear Notes.

---

April 27, 2026, at 2:30:34 PM

This afternoon I’m thinking, again, about simplifying my digital life. Specifically: whether I could get by with just my iPhone and iPad.

The MacBook Pro is endless. Options, tinkering, decisions. The iPad isn’t. That’s the appeal.

---

April 22, 2026, at 10:17:28 AM

I'm linux curious. I think the curiosity is inspired by seeing a number of macOS users migrating to linux. Some like it some don't. I used Linux Mint years ago and as I recall I liked it. So for me it be something to learn or more appropriately re-learn. 

What's holding me back is a computer. The way I understand it, Linux isn't compatible with silicon Macs so I would need to purchase a new or used intel computer. And since this would be nothing more than a way for an old retired guy to kill some time I really don't want to spend the money for a new or used computer.

---

April 18, 2026, at 11:38:21 AM

I’m feeling a little guilty this morning for neglecting my iPad — though I do use it almost every day, mostly as a TV for about an hour. I don’t do any real work on it. That happens on my MacBook Pro.

So this morning I decided to do my writing in Drafts on my iPad. That’s what I’m doing right now.

The writing experience on the 11” iPad with the Magic Keyboard is genuinely enjoyable. I’m using Full Screen App mode. Windowed Apps mode feels clunky on an 11” screen, and I prefer working in one app at a time anyway. That said,  I do miss Slide Over and Split View and hope Apple brings them back at some point.

If I didn’t have an 11ty blog that requires macOS, I could probably live on the iPad. But I never seem to stick with it.

---

April 17, 2026, at 5:10:24 PM

I'm experimenting with Unread using the free Unread Cloud as my RSS reader in place of NetNewsWire, hoping that Unread Cloud will replace Feedbin, saving me $50 a year. We'll see?

---

April 8, 2026, at 9:32:15 AM

This caught my attention this morning:

[Jack Baty](https://copingmechanism.com/wednesday-april-8-2026/)

> Almost no one visits my blogs directly. 90% of visits are via RSS. This means that what the pages look like doesn't matter to anyone but me. I wish it didn't matter to me. Things sure would be simpler.

Same with this blog, 90% of visits are via RSS.

---

March 28, 2026, at 2:35:34 PM

> Vibe coding may not take a professional developer from 10 to 100, but it takes a lot of regular folks from 0 to 1 or more. That's huge and amazing.

[Jack Baty](https://copingmechanism.com/where-are-all-the-ai-apps-everywhere/)

---

March 28, 2026, at 11:22:03 AM

I love [Drafts](https://getdrafts.com). It's been my staple for capture and writing for years, and I have it automated exactly the way I want it. Familiar like an old friend. I keep experimenting with other apps, but I always come back to Drafts. I'm done experimenting.

---

March 22, 2026, at 10:30:01 AM

Images for 11ty blog posts via GitHub + Statically CDN

Keep images out of the main site repo. Store them in a separate public GitHub repo and serve them through Statically, which resizes and converts on the fly.

**Setup**
- Created a public GitHub repo for images 
- Upload images as `.jpeg` (not `.heic` — browsers can't display HEIC natively)

**URL Template**

https://cdn.statically.io/img/gh/USER/REPO/BRANCH/FILENAME?width=800&format=webp

**Usage**

Standard Markdown — no 11ty config changes needed

---

March 14, 2026, at 9:41:39 AM

I've been using Firefox instead of Safari lately. A few reasons:

It clears cookies and history on close and you can set exceptions for sites you want to stay logged into. Every site I use works in Firefox without issues. And the Bitwarden extension is solid.

That's it. No regrets.

---

March 10, 2026, at 2:34:49 PM

> How Anyone Can Score Apple's Educational Discount 
> 
> According to Apple, the Education Store only applies to "current and newly accepted college students and their parents, as well as faculty, staff, and homeschool teachers of all grade levels." But this is the (open) secret of Apple's Education Store: While the discounts are supposed to be for students, educators, and parents, anyone can shop the Education Store and take advantage of the same savings. There is no proof required when accessing the Education Store online in the U.S.—it's just a different section of the Apple Store website. Once you're in, you're in, and you can get the same discounts as anyone Apple would intend the discount for.
> 
> That includes, of course, the MacBook Neo, which starts at just $499 on the Education Store (for the 256GB model).

[Lifehacker](https://lifehacker.com/tech/apple-education-discount-explained)

I tested this and it works. I'm not sure how ethical it is, but if you want to give it a shot, here's the [link to the Education Store](https://www.apple.com/us-edu/store). 

---

March 9, 2026, at 9:47:20 AM

I'm experimenting with Bear as a replacement for Drafts — for blog posts, notes, journal entries, and archive storage.

One thing I like: if I ever need to recover a specific note, I don't have to overwrite my current data. I can restore from a Bear backup by renaming the `.bear2bk` file to `.zip`, unzipping it, and pulling out individual notes as `.textbundle` files. Plain text, accessible, no drama.

---

March 5, 2026, at 5:06:39 PM

[I Write Like](https://iwl.me/) from [Coding Robots](https://www.codingrobots.com/) is a free Mac web app that packs a surprising amount into one place — Markdown preview, style analysis, readability scoring, AI editing. It's not how I write, but if you're looking for a no-install, just-open-and-go Markdown editor for occasional writing, it's a solid option.

---

March 4, 2026, at 10:09:46 AM

M5 MacBook Pros: Fine Computers With an Asterisk

> That said, there’s an asterisk here. The M6 MacBook Pro is expected before the end of this year, and it’s rumored to be a substantial redesign with OLED displays, a touchscreen, the notch replaced by a Dynamic Island, and chips built on TSMC’s 2nm process. If even half of those rumors pan out, it will be the biggest MacBook Pro refresh in years. If you’re thinking about buying an M5, go into it with open eyes.

[MacSparky](https://www.macsparky.com/blog/2026/03/m5-macbook-pros-fine-computers-with-an-asterisk/)

---

March 3, 2026, at 2:51:36 PM

I'm adding notes back to my site. This is a test post to make sure that the RSS feed is working?

---

January 31, 2026, at 10:48:38 AM

I came across [plaintextproject.online](http://plaintextproject.online) and, after reading a few posts, was reminded why I keep all my writing, journals, notes, and quotes in a repository of markdown files instead of trapping them in a proprietary database app.

[Source](https://ellanew.com/2025/01/19/ptpl-191-answer-8-questions-why-plain-text) 

---

January 28, 2026, at 9:28:53 AM

[Howard Oakley](https://eclecticlight.co/2026/01/27/should-you-restart-or-cold-boot/)

**Should you restart or cold boot?**

> Summary
> 
>  * Perform a cold boot by shutting down, waiting at least ten seconds, then starting up again.
>  * A cold boot may sometimes be more effective at fixing problems than a restart.
>  * If you have tried restarting your Mac to address a problem and that didn’t help, try a cold boot.
>  * Cold booting may be more effective at addressing problems with external boot disks, or possibly with other peripherals.
>  * We don’t fully understand why a cold boot might differ in effect from a restart, but it could.
>  * There is no evidence that a Mac should always, or usually, be cold-booted rather than restarted.

Helpful information to have.

---

January 26, 2026, at 3:17:19 PM

[Giles Turnbull](https://gilest.org/notes/2026/not-moaning-ai/) 

> Gemini and other tools like it aren’t intended for me - they’re for people who find writing hard. I find it easy. Of course I’m going to be dismissive, of course I’m going to want it to stop pestering me. Some people will welcome that.[…] So, sure, I don’t value LLM words for my own purposes, but I can see why some people might.

---

January 25, 2026, at 3:19:21 PM

It's snowing and blowing, with a temperature of 24 degrees but a windchill making it feel like 10. We've already accumulated a solid 8 to 10 inches of snow. I've cleared the back porch, the roofs of the shed and chicken coop, and the cars twice already, and I need to do it again. I also used the snowblower to clear some walkways in the yard. So far, we haven't lost power, fingers crossed 🤞.

---

January 24, 2026, at 9:25:14 AM

It's really fucking cold this morning. The temperature is currently 11 degrees, with a wind chill of -3. A major storm is expected tomorrow, bringing snow, sleet, and ice. We spent yesterday preparing for it. I checked the heating oil, and we have plenty. I'll bring in a good supply of firewood this afternoon.

---

January 20, 2026, at 4:37:26 PM

For the past few days, I've been using Raycast. Today, I'm back to Alfred, my go-to. 

---

January 14, 2026, at 2:09:59 PM

[Adactio: Journal—Switch](https://adactio.com/journal/22355)

> A bit has been flipped on Google Search.
Previously, the Googlebot would index any web page it came across, unless a robots.txt file said otherwise. Now, a robots.txt file is required in order for the Googlebot to index a website.

---

January 14, 2026, at 9:37:46 AM

[Andre Franca, Why People Should Not Ask for Donations or Money to Run Their Own Personal Blog](https://afranca.com.br/why-people-should-not-ask-for-donations-or-money-to-run-their-own-personal-blog/)

> Why do you run a blog? Is it to make a living, or is it a hobby? If you write from your small corner of the internet for pleasure, to meet new people, or simply for engagement, then you probably shouldn’t ask for money for it. Here's why:
>
> […] 
>
> First, asking for donations creates an implicit transaction, even when framed as "optional". Readers may feel entitled to certain topics, frequency, or opinions.
> 
> Second, financial incentives often (if not always) influence behavior. Writers may unconsciously avoid controversial opinions, difficult topics, or experimental ideas out of fear of alienating supporters. This certainly leads to self-censorship, where authenticity is sacrificed in favor of maintaining income. There are many examples of this among content creators out there.
> 
> Third, the barrier to entry for blogging has never been lower. Today, there are countless ways to build an online presence, and running a blog can cost little to nothing. When the costs of running a blog are minimal or nonexistent, requesting money becomes harder to justify, especially for a purely personal website.
>
> […] 
>
> Finally, without financial pressure, writers are free to write irregularly, change direction, or even stop altogether. At least, that is how I feel about this blog.

_For my own site_, I agree in principle.

A personal blog, for me, is my space where I share how I'm using my tech, random thoughts, and the occasional rant. I don't want to feel obligated to produce posts, stick to specific topics, or maintain consistency. Even optional donations can alter that dynamic, at least in my own mind.

Blogging isn't expensive anymore. A domain and basic hosting cost very little, and I'm happy to cover that expense myself.

I appreciate that my blog doesn't have to perform. It doesn't need to grow or justify its existence. It can be valuable to a few people, or just to me.

What are your thoughts?

---

January 10, 2026, at 4:05:52 PM

**Render Migration**
- ldstephens.net moved from Netlify → Vercel → Render due to Netlify’s credit-based free plan.
- Chose Render for predictable pricing, static-first hosting, and fewer surprises.

*Redirects*
- All redirects defined in `render.yaml`.

*Bots & Crawlers*
- `robots.txt` works normally on Render as a static file.

*Verification*
- Confirmed redirects for 2017 and 2018 posts.
- Redirect behavior validated for all posts and RSS.

*Result*
- Site is live on Render.
- Redirects and RSS preserved.
- Migration complete.

---

January 8, 2026, at 10:50:06 AM

Lately, I’ve noticed something about how and where I write. When I sit down to write on my MacBook Pro, I often miss keys or lose my place on the keyboard. I chalk that up to having short fingers. Some keys just aren’t comfortable to reach.

On my 11" iPad with the Magic Keyboard, it’s a different story. I type faster and more accurately, probably because the keyboard is more compact.

This makes it pretty clear that I should be doing most of my writing on the iPad, and using the MacBook Pro for final editing and processing.

I wrote this on my M2 iPad Air in Drafts.

---

January 5, 2026, at 9:40:01 AM

[Andre Franca](https://afranca.com.br/the-saas-takeover/)

> Some days I imagined the time when I could actually buy software. Pay once, install it, use it for years, done. It looks like every tool wants to live in my credit card, and even the simplest app insists on a monthly relationship. That didn’t happen by accident. I mean, the world didn’t wake up one day and decide SaaS was more elegant. It took shape as a practical solution, and over time it became the model users were expected to accept.[…] But then comes the uncomfortable side.[…] I’ve seen products ship updates no one asked for, just to justify another email saying "we’re evolving...". I've seen softwares growing heavier, more complex, and somehow less useful, all in service of looking busy enough to deserve its monthly fee.

Interesting post by Andre. As I mentioned in my previous note, I'm eliminating my last few app subscriptions in 2026. For everything I need to accomplish on a computer, I have either a paid or free app that meets my requirements.

---

January 4, 2026, at 10:04:16 AM

In 2026, I’m letting go of the last couple of subscription apps I still use. I won’t be renewing my <strike>Drafts subscription in April</strike> my Simple Scan subscription in May.

Leaving Drafts behind is harder than I expected. I’ve used it since 2014, and so much of how I think and work is wrapped up in its workflows and muscle memory. <strike>But I’ve realized I can get where I need to go with a combination of iA Writer and Apple Notes.</strike> 

---

January 1, 2026, at 9:25:49 AM

The new year begins with more snow, wind, and cold. 🥶

Happy New Year!

---

December 22, 2025, at 9:27:41 AM

[Jim Nielsen](https://blog.jim-nielsen.com/2025/dont-use-ai-browsers-they-say/
)

> [I recommended](https://blog.jim-nielsen.com/2025/ai-browsers-frontier-security/) against using an AI browser unless you wanted to participate in a global experiment in security.[…] Well, now the experts (that you pay for) have weighed in. Gartner, the global research and advisory firm, has come to the conclusion that agentic browsers are too risky for most organizations.

---

December 21, 2025, at 2:52:47 PM

> NFL Streaming Fragmentation: I’m tired of these leagues sprinkling their games across a million different outlets so I have to have a million different subscriptions to watch them all.

[jcarucci](https://talk.macpowerusers.com/t/nfl-streaming-fragmentation/43661?)

It's not just the NFL; it's true for all sports. I used to watch way more sports than I do now because of this very reason.

---

December 18, 2025, at 3:29:17 PM

I updated the Uses page on this site today and realized that I hadn't included [HoudahSpot](https://www.houdah.com/houdahSpot/) in the Mac Utilities section.

HoudahSpot is my go-to tool for file searches. It consistently finds what I'm looking for when Finder or Alfred often fail. Now, I don't even bother searching for files in Finder, Spotlight, or Alfred; I go straight to HoudahSpot.

---

December 16, 2025, at 9:01:08 AM

[Greg Morris](https://gregmorris.co.uk/the-questions-ill-never-see/)

> I've been noticing some traffic on my blog from LLM based search. Small little drips of visitors from ChatGPT, Perplexity, and similar search tools. Not huge amounts, but enough to make me curious about what's actually happening.[…] The reality is this is probably just what publishing on the web looks like now. Your work gets ground up, fed through an LLM, and spat out as part of someone else's answer. You get a referral if you're lucky. Most of the time you probably don't even get that.

I've noticed the same thing.

---

December 13, 2025, at 11:08:27 AM

[macosxguru, Window Managers? Why?](http://bicycleforyourmind.com/window_managers)

> Window managers don’t make sense to me. I have tried a whole host of them.[…] I am a one document, one application at a time, kind of guy.

I work with one document and one app at a time on my 14” MacBook Pro, rarely needing more than one window open. I switch between applications using ⌘+Tab.

---

December 10, 2025, at 10:01:06 AM

[Chris Hannah](https://chrishannah.me/where-i-write-on-the-internet/)

> Ever since I started writing on the internet, I've had a tendency to want to constantly start from scratch, switch platforms, change domain name, etc.

Sounds familiar ¯\_(ツ)_/

---

December 3, 2025, at 10:15:47 AM

I waste a lot of time trying to create automations for situations that rarely occur.

---

December 1, 2025, at 9:35:42 AM

> [Federico](https://www.macstories.net/stories/wading-back-into-the-liquid-glass-pool-the-macstories-os-26-app-roundup-continued/): 2025 has been the year that I’ve fully embraced [Drafts](https://getdrafts.com/) as my Markdown text editor/notepad of choice, and that’s all thanks to AI. Let me explain: thanks to the advancements in coding for models like GPT-5 and Sonnet 4.5, I’ve been able to turn Drafts into a highly personalized, extensible plain text editor that – unlike Obsidian – is _natively_ integrated with Apple’s design language and latest platform features. That was never the case with Obsidian, which is an Electron app at its core and can’t match the pace of truly native apps for iOS and iPadOS. With Drafts, I get to have my cake and eat it too; I can “vibe-code” my own actions thanks to Claude, and I don’t have to give up on the nice perks that come with an application that is frequently updated for the latest Apple APIs.
> 
> […]
> 
> In a sea of so-called “opinionated” text editors that often use that adjective as an excuse for their lack of features, Drafts has managed to keep its simplicity while unlocking incredible potential for power users. If you haven’t played around with Drafts in a while, its latest updates for iOS, iPadOS, and macOS 26 are a great opportunity to test the app again.

---

November 29, 2025, at 11:10:13 AM

[Validate Everything | James' Coffee Blog](https://jamesg.blog/2025/11/28/validate-everything)

> I made a new page on my website called “Validate Everything”. The web page lets you paste in a URL and automatically generates links to validators like the WAVE accessibility validator, the Google Rich Results Test tool, microformats testers, and more. I added tools I have used in the past to validate or understand the markup behind web pages.
> 
> ​[…]
> 
> You can [try out the page today](https://jamesg.blog/validate-everything), and [see the source code on GitHub](https://github.com/capjamesg/validate-everything).

---

November 28, 2025, at 2:22:37 PM

I’ve been digging into Scott Galloway’s take on healthcare, something he talks about a lot on [Pivot](https://podcasts.voxmedia.com/show/pivot) and honestly, his phased Medicare expansion idea makes a lot of sense for America. He thinks the path to a national system isn’t some overnight revolution. It’s a slow rollout: cut the Medicare age by two years every two years until it covers everyone.

65 → 63 → 61 → all the way down to zero.

It’s a simple way to move to a real Medicare for All. Hospitals and insurers get time to adjust. People get coverage without waiting for Congress to agree on the perfect plan. 

I don’t agree with Scott on everything he says, but this one strikes me as both practical and humane. *Healthcare as a right*, implemented with a plan.

---

November 27, 2025, at 3:16:34 PM

The [Orion browser](https://orionbrowser.com/) is now officially out of beta, with version 1.0 released. I tested it several times during the beta phase and wanted to revisit it now that it has launched. I installed it yesterday, customized the settings, and will be testing it over the next few days to see if it offers any advantages over Safari.

---

November 26, 2025, at 10:00:08 AM

> Take 30 minutes this week to list every critical service you rely on. Ask yourself: If this service vanished tomorrow, how would I recover? The answer will guide your first step toward true data sovereignty.

[Clayton Errington](https://claytonerrington.com/blog/local-archiving/)

---

November 23, 2025, at 10:46:08 AM

App Store refund denied!

I requested a refund for Ulysses through the App Store, but it was denied. I explained that its markdown isn't compatible with my 11ty site. Given this, I doubt I'll receive the refund, so I might as well use it. 

So, here I am, setting it up once more. I need to decide on its purpose. The most suitable option would be to make it my writing repository.

* Ideas
* Drafts
* Published
* Journal
* Notes
* Quotes

---

November 22, 2025, at 11:07:27 AM

> An Opinionated Guide to Using AI Right Now
>
> What AI to use in late 2025

[Ethan Mollick](https://www.oneusefulthing.org/p/an-opinionated-guide-to-using-ai
)

---

November 18, 2025, at 9:00:13 AM

I was thinking this morning that maybe my setup should be Drafts and iA Writer instead of Drafts and Ulysses. I prefer keeping everything in plain text files anyway, not in proprietary databases like Drafts, Ulysses, or Bear. I could just as easily pair Drafts with Devonthink since it already indexes all my folders. And if I need a file-based editor, I’ve got BBEdit, though I already own Devonthink and iA Writer, so iA Writer could fill that role too.

The other thing that crossed my mind is that Drafts is really a text capture and processing app that can also handle writing. Ulysses and iA Writer are dedicated writing apps.

At some point I should just make a decision and quit flip-flopping. Wishful thinking ¯\_(ツ)_/

---

November 15, 2025, at 9:31:12 AM

Yesterday, while working on a new post for ldstephens, I had a couple of research pieces open. I kept bouncing back and forth between what I was writing and the reference docs, clicking around way more than I wanted to. I've been doing it this way for years.

Frustrated I said to myself, “There has to be a better way to do this.”
Turns out there is. Tabs. I opened each document in its own tab, and switching between them became effortless. Sometimes the simplest solutions right in front of your nose.

---

November 14, 2025, at 2:46:39 PM

My first few days [using Ulysses](https://ldstephens.net/blog/back-to-ulysses/) have been an adjustment. I'm rethinking my workflow for processing blog posts and adding notes.

I've figured out the blog post part figured out. I'm enjoying writing in Ulysses and prefer the organization of using groups and folders instead of tags. I can easily drag a completed post directly into my 11ty site's post folder, which is straightforward.

The friction arises when I add a new note entry. I need the content in HTML format for the RSS feed.xml, but when Ulysses copies as HTML, all the syntax is escaped, making it messy to clean up. I'm working on a workaround for that. One option is to use PopClip's copy to HTML feature.

This is still a work in progress.

---

November 13, 2025, at 3:28:08 PM

This afternoon, while reading the MPU forum, I came across a post discussing menu bar managers. Several posters mentioned that they had stopped using third-party managers and were now using the built-in macOS 26 manager. Intrigued, I decided to give it a try. By being selective and only including items in the menu bar that I actually used, I managed to access everything I needed without any hidden items behind the MacBook Pro notch. I was even able to delete Ice.

---

November 7, 2025, at 3:38:23 PM

"The smarter, more capable version of Siri that Apple is developing will be powered by Google Gemini, reports Bloomberg. Apple will pay Google approximately $1 billion per year for a 1.2 trillion parameter artificial intelligence model that was developed by Google."

This could be either good or bad. We’ll just have to wait and see.

[Source](https://www.macrumors.com/2025/11/05/apple-siri-google-gemini-partnership/)

---

November 3, 2025, at 1:54:00 PM

[Joan Westenberg](https://www.joanwestenberg.com/p/be-a-magpie-you-ll-get-more-done)

> We are in what might be called the golden age of productivity discourse. There are more systems, frameworks, and philosophies for organizing your life than ever before in human history.[…] The optimal approach isn't to pledge allegiance to one system and defend it against all competitors. The optimal approach is to steal liberally from everything and build something that actually functions for your specific brain.

---

October 28, 2025, at 4:45:43 PM

I have been inconsistent with my Daily Note lately; it has been hit or miss.

Inspired by [Thomas Rigby](https://thomasrigby.com/posts/jrnl/)

> I operate a "Day Note" kind of set up whereby I have a single markdown file for each work day that I fill with scratches, brain dumps, and to-do's.

I created a Keyboard Maestro macro to run a Daily Note entry using the keyboard shortcut ⌃+⌘+D for iA Writer.

---

October 28, 2025, at 1:50:36 PM

“Happiness is not about having everything you want, but loving what you have.”

Charlotte Chopin

---

October 26, 2025

10:48:25 AM

It's been in the 30s the last few mornings here in central New Jersey. We're close to peak fall color. This afternoon I'm going to mow the grass for what will be the last time until next spring. Of course, I use it along with the leaf blower to clean up all the leaves that are starting to fall.

2:37:51 PM

I mowed the entire lawn, and the last thing was the trail that goes around the property. Unfortunately, the transmission belt on my Cub Cadet ZT1 zero-turn mower broke about a quarter mile back in the woods. Shit!

Now I’ll have to tow it out and get it fixed, as it doesn’t look like a repair I can handle myself.

---

October 24, 2025, at 2:22:43 PM

A couple weeks ago, I mentioned wrapping up a few projects to get ready for winter. One of them was firing up the Yardmax 30-ton splitter to make sure it was ready to go. Yesterday, I split and stacked about a third of a cord of wood. Still more to go.

---

October 16, 2025, at 2:19:36 PM

I relocated this website from Netlify to Vercel because of the faster build times and the complimentary 30-day analytics.

---

October 13, 2025, at 7:43:27 PM

Writes and Write-Nots

> writing is thinking. In fact there's a kind of thinking that can only be done by writing.[…] If you're thinking without writing, you only think you're thinking.

[Paul Graham](https://paulgraham.com/writes.html)

---

October 13, 2025, at 1:59:07 PM

The weather has been shit for the past couple of days. A nor'easter has been relentlessly dumping rain with strong winds.

---

October 6, 2025, at 1:35:04 PM

I’ve experimented with other apps that could potentially replace Drafts. I’m not sure about my motivation for doing that. However, what I’ve concluded is that all the automations I’ve created and rely on in Drafts can’t be easily replicated, if at all, in apps like MarkEdit, iA Writer, Bear, etc.

---

October 4, 2025, at 4:17:48 PM

Today, I completed several projects in preparation for winter. I fired up the Yardmax 35-ton splitter to make sure it’s ready for a workout this week. I also cleaned out the old ash from the burn barrel to prepare it for use. Additionally, I did some cleaning in one of the chicken coops.

The one big tasks coming up this week is cutting logs from trees that were felled in the spring. I plan to cut the logs into 14-inch pieces, which is the ideal length for our wood burner, and then split them into firewood-sized pieces with the splitter. When all is said and done, I expect to have a cord and a half of firewood.

---

October 1, 2025, at 11:15:29 AM

I have the Bear Notes app installed on my MacBook for occasional use. A few weeks ago, I renewed my subscription to test something in the iOS app. However, what I was testing didn’t work, so I requested a refund and received it. I deleted the app from my iPhone and continued to use it occasionally on my MacBook with no syncing.

A couple of days ago, I received a notification that Bear Web Clipper 2.0 is out, and I wanted to test it on my iPhone, so I reinstalled the app. To my surprise, when I opened it, I found that Pro was enabled and valid through August 26, 2026. The app shows that my subscription is canceled, yet Pro is still enabled. ¯\\_(ツ)_/

---

September 30, 2025, at 2:06:56 PM

I was looking for something to do this morning, and since I enjoy learning new things, I decided to download and install Sublime Text. I've been configuring it to manage this 11ty site, and it's been a fun way to learn something new.

---

September 29, 2025, at 10:05:17 AM

I’ve adjusted to Liquid Glass, but I'm finding it hard to adapt to the search bar being at the bottom in iOS 26. Years of muscle memory with the search bar at the top is hard to break. It would be nice if Apple offered the option to place the search bar at either the top or bottom, like in Safari, but they probably won’t. I’ll just have to get used to it.

---

September 25, 2025, at 8:48:25 AM

I wasted a lot of time testing my site on micro.blog yesterday. I was bored, so that’s what I decided to do to fill my day.

---

September 23, 2025, at 8:46:58 AM

I gave up experimenting with Spotlight, hoping that I could replace Alfred with it. I got close, but that involved some jury rigging that I wasn’t comfortable with. So Alfred it is.

---

September 22, 2025, at 8:45:30 AM

Fall is here in the Northeast. A couple of weeks ago, we had the annual service on the heater boiler done. Yesterday, we took the air conditioners out of the windows and are now in the basement for storage until next summer. So now we’re all set for the colder weather that’s to come.

---

September 20, 2025, at 4:35:31 PM

I'm finding the Liquid Glass UI in Drafts on the iPad a bit tricky to get used to. I don't use my iPad that much so it's not a big deal. And even at that, I do most of my writing on MacBook Pro. But as I often say, I'm faster and more accurate typing on the iPad 11" keyboard. Ya know, short fingers. 

I’ll use my iPad more for the next few days to get used its Liquid Glass UI.

---

September 19, 2025, at 1:15:28 PM

[Brandon on Commercials](https://brandons-journal.com/2025/09/16/commercials.html)

> It’s almost like you can’t escape certain genres of commercials and the two right now that I’m fucking done with are: sports betting and pharmaceuticals.

Yep, agreed!

---

September 18, 2025, at 1:55:52 PM

[The Verge](https://www.theverge.com/news/780757/samsung-brings-ads-to-us-fridges)

> A software update rolling out to Samsung’s Family Hub refrigerators in the US is putting ads on the fridges for the first time. **The “promotions and curated advertisements” are coming despite Samsung insisting to The Verge in April that it had “no plans” to do so.**

Sure glad we have a dumb refrigerator. 

---

September 17, 2025, at 10:44:21 AM

Been experimenting with the new Spotlight in macOS 26, thinking it could replace Alfred. The conclusion is it can’t. Spotlight basically does everything the free version of Alfred does, and I use several of the Power Pack’s features.

---

September 16, 2025, at 12:33:24 PM

In macOS 26 Safari, when I have multiple tabs open, I can’t easily identify the active tab. Additionally, I find the color tinting that matches the active website to be distracting. 

---

September 13, 2025, at 10:02:21 AM

> So I pop open the root directory in the terminal and init Claude Code.
> 
> Then I say: "please look over the 30-40 most recent files in the blog posts folder and - concentrating on the ones that aren’t like finished posts (because I will have published those) - give me half a dozen ideas of what to write a blog post about today."

[Matt Webb](https://interconnected.org/home/2025/09/12/claude)

---

September 11, 2025, at 9:22:50 AM

My initial reaction to Drafts 48, which aims to support OS 26 for iPhone, iPad, and Mac, is negative. The loss of the Workspace Bar on iOS and iPadOS is a significant drawback for me, as it requires extra clicks or taps to perform tasks that used to be done with a single click.

---

September 10, 2025, at 2:10:11 PM

Do I even need a read-later app?  Why not read right in the RSS reader app. Reeder and NewNewsWire both have an excellent reading experience.   

---

September 9, 2025, at 9:05:38 AM

> Challenges and Streaks.[…] Now let’s jump back to the blogging challenges that kind of triggered this post, I see that the more people who I usually really enjoy reading posts from write these less than lorem ipsum posts, it feels like they don’t care about writing it, they write not because they want to, but because they feel an obligation to, to not be a failure in not reaching their goal, them treating their writing more as a way of pushing out “content” than wanting to share something, or writing something they even care a little bit about makes me as a reader not care either. The insidious thing though is that this also colours their other writing, the more slop someone shares, the harder it gets for me to care as well, and the itching to just unsubscribe from something that neither the writer, nor myself really seem to care about grows.

[Sotolf](https://sotolf.codeberg.page/posts/challenges-and-streaks/)

---

September 8, 2025, at 9:14:12 AM

I used to have a lot of bookmarks that I had saved over the years, but I never referred back to them. So, a few months ago, I decided to delete them and no longer collect them. Now, I’m wondering if I should do the same with quotes that I’ve collected and never refer back to.

---

September 6, 2025, at 4:35:48 PM

Health Secretary Robert F. Kennedy Jr. has canceled nearly $500 million of grants and contracts for developing mRNA vaccines, the Department of Health and Human Services [announced on Tuesday](https://www.hhs.gov/press-room/hhs-winds-down-mrna-development-under-barda.html).

There is no cure for stupid!

---

September 6, 2025, at 11:15:43 AM

Test

---

September 5, 2025, at 2:13:34 PM

Got my COVID and flu shots today—in spite of RFK Jr. Feeling great and fully upgraded with the latest tracking chips. 💉📡

---

September 5, 2025, at 9:51:26 AM

There are only two of us, and shit our grocery bill is almost $300 a week shopping at Walmart. I can’t imagine what a family of four or five would spend. 🫣 

---

September 3, 2025, at 9:06:05 AM

> [Salesforce](https://www.cnbc.com/quotes/CRM/) has cut 4,000 of its customer support roles, CEO Marc Benioff recently said while discussing how artificial intelligence has helped reduce the company headcount.[…] “It’s just a growth at all costs mindset,” Zitron said. “The only thing that’s important is growth, even if it ruins people’s lives. Even if it makes the company worse and provides an inferior product.”

[CNBC](https://www.cnbc.com/2025/09/02/salesforce-ceo-confirms-4000-layoffs-because-i-need-less-heads-with-ai.html)

---

September 2, 2025, at 3:10:23 PM

I developed a Quick Action in Goodlinks that enables me to send highlights directly to an iA Writer inbox folder. 

`ia-writer://x-callback-url/new?text=[highlights]&path=/Inbox/`

---

September 1, 2025, at 2:05:24 PM

You know what sucks about getting old? Shit stops working, and it needs to get fixed.

---

August 31, 2025, at 3:57:32 PM

I’ve been thinking about my iPad this morning and how I can make better use of it. I have the Apple Pencil and GoodNotes, but I don’t use it much unless I have a specific purpose, which I don’t. Consumption, that’s it.

Shit, I’m so much faster and more accurate typing on the iPad Magic Keyboard. And Drafts on the iPad is beautiful.

---

August 29, 2025, at 11:34:58 AM

The other day, I switched back to Wipr on my iPhone and iPad. Today, I switched back to Wipr on my MacBook Pro. In my experience, Wipr just performs better than uBlock Origin Lite. 

---

August 26, 2025, at 2:31:37 PM

This may have been mistake, but I renewed my annual subscription to [Bear.app](https://bear.app). I’m experimenting with using it in place of Drafts. I like the cleaner simpler Bear UI.

---

August 25, 2025, at 5:30:07 PM

I’ve been using the uBlock Origin Lite blocker extension on my iPhone, but I switched back to Wipr today for a specific reason. Wipr blocks ads and trackers in the in-app browser (SFSafariViewController), while uBlock doesn’t.   

---

August 22, 2025, at 10:50:30 AM

I switched back to Alfred this morning. I missed Alfred’s Universal Actions, among other things. Raycast has nothing like that that I’m aware of. Let me know if I’m wrong about that.

---

August 21, 2025, at 2:39:43 PM

I made a few minor changes to the footer of my sites today. I’ve cross-linked ldstephens.net and weblog.ldstephens.net.

---

August 20, 2025, at 11:42:13 AM

I installed Raycast yesterday and now have it customized to the way I like it. It has now replaced Alfred.

---

August 18, 2025, at 3:54:09 PM

I listened to Steph Ango on the Decoder podcast today and realized I haven't experimented with Obsidian in a while. Perhaps it’s time to revisit it, so I downloaded the app. Then I remembered Manu's post, “Sticking with it.” As quickly as I installed it, I deleted it. I already have a solution that works, so I resisted the temptation to experiment 👏.

---

August 16, 2025, at 10:08:13 AM

Analytics can be tricky. The numbers look low, but they don't tell the whole story. They only count people who click through to the site, not the ones quietly following along in RSS. So the stats are really just a snapshot of the drive-bys, not the regular readers.

---

August 11, 2025, at 2:34:12 PM

iPadOS 26 beta 6 is out today, and I'm downloading it as I write this. With this update, I'm getting off the beta train and waiting for the public release.

So far, iPadOS 26 hasn't changed the way I use my iPad. Most of the time, it sits in a drawer, unused--except for the rare occasions when I use it as a second TV.

---

August 9, 2025, at 11:43:23 AM

I packed up my M1 MacBook Air for shipping to OWC-SellYourMac. I’ve used them before, and they’ve always offered a good price and a quick turnaround time for getting my check. 

---

August 8, 2025, at 1:20:22 PM

> Choosing human-readable file formats is an act of technological sovereignty. It's about maintaining control over your data, ensuring long-term accessibility, and building systems that remain comprehensible and maintainable over time. The slight overhead of human readability pays dividends in flexibility, durability, and peace of mind. These formats also represent a philosophy: that technology should serve human understanding rather than obscure it. In choosing transparency over convenience, we build more resilient, more maintainable, and ultimately more trustworthy systems.

[Adële's blog](https://adele.pages.casa/md/blog/why-I-prefer-human-readable-file-formats.md)

---

August 6, 2025, at 2:12:25 PM

It looks like the latest iPadOS 26 beta fixed an issue I was having with Drafts. 

---

August 4, 2025, at 8:41:27 AM

I have a lot of files in iCloud that could just as easily live on my local drive, especially now that I have a whopping 512 GB SSD on my M4 MacBook Pro. If I were to move those files to local storage, I’d need to make a few adjustments to some Hazel rules, Drafts actions, and Devonthink indexing. Just thinking out loud.

---

August 3, 2025, at 9:43:05 AM

> The incessant hand-wringing over the "dangers" of LLM use has become so tedious. People who have no idea what they're talking about are pasting together bits from other social media rants and telling us WHAT WILL DEFINITELY HAPPEN if we continue to use LLMs. **None of us have any idea what will happen**, so please stop pretending that you do.

[Jack Baty](https://daily.baty.net/posts/2025/08/03/We-don-t-know-what-probl.html)

---

August 1, 2025, at 4:22:32 PM

I received my M4 MacBook Pro today. I set it up using Migration Assistant. I had to grant several permissions, log in to a few items, and add some app licenses. Apart from these minor issues, everything seems to be working fine. However, I’ve encountered a problem with the Hidden Bar and the notch that hides menu bar items.

---

July 30, 2025, at 9:40:25 AM

> Today the Apple TV app kicked off the first of a planned 14-day ‘Summer Deal of the Day’ promo, offering steep discounts on featured titles.

Well isn't that just dandy! More fucking advertising.

[Source](https://9to5mac.com/2025/07/29/apple-tv-app-launches-summer-deal-of-the-day-with-daily-discounts/)

---

July 30, 2025, at 9:34:33 AM

To simplify my choice of text editors, I have removed iA Writer and MarkEdit from my MacBook. I'll use Drafts and BBEdit.

---

July 29, 2025, at 12:03:56 PM

I wish I had kept a record of all the books I’ve read. Now that I’m reading again, I can’t recall which books from my favorite authors I’ve read and haven’t read.

I read samples of books before buying, and quite frequently, I find myself thinking I’ve read that before.

---

July 28, 2025, at 2:52:04 PM

MarkEdit received an update today, which referenced some additional themes. I experimented with a few, but it took me some time to figure out how to use them. Interestingly, adding one of them didn’t add it to the list of themes in MarkEdit Settings. Instead, it’s an extension that allows for editor customization and overrides the built-in themes.

---

July 28, 2025, at 11:16:42 AM

Done with iA Writer again. Note to self, stop trying to like it!

---

July 28, 2025, at 9:23:17 AM

One of my complaints with iPadOS 26 is that Split View and Slide Over are gone from Full Screen App.

---

July 24, 2025, at 3:50:43 PM

I installed iA Writer on my MacBook again. We’ll see how long it lasts?

---

July 24, 2025, at 8:36:43 AM

I’m always changing my mind about what writing tool I want to use.

MarkEdit is clean, file-based, and built for Markdown—great for blog posts and journal entries. It keeps me focused and fits the kind of consistent, reliable workflow I’m aiming for.

Drafts has been part of my routine for years. It’s perfect for capturing text and sending it wherever I need, even if it’s not really built for longform writing.

So for now, I’ll keep using Drafts for capture and quick notes, then move writing to MarkEdit. Since it’s Mac-only, I’ll use iA Writer or 1Writer on my iPhone and iPad.

At least, that’s the plan—until I change my mind again.

---

July 21, 2025, at 7:05:02 PM

I was fiddling with my blogs today and made a few updates.

On ldstephens, I moved the slash pages out of the About page and into the main navigation. I also took out the link to the weblog.

Over on weblog.ldstephens, I rebuilt the site using modified version of the 11ty base blog and added a background color. Now both blogs have the same layout.

Still not sure if I'll link to weblog.ldstephens from ldstephens. There's already a link going the other way in the nav.

---

July 17, 2025, at 2:15:19 PM

I changed how I’m using weblog.ldstephens.net. Instead of a separate standalone site, I have integrated it with ldstephens.net as a slash page.

---

July 13, 2025, at 3:24:07 PM

> For personal journaling, I’ve used Org-journal in Emacs for years. However, there’s nothing like Day One for dealing with photos, geolocation, and resurfacing past entries with the “On This Day” feature. Plus, mobile. So I’ve continued using Org-journal, but at the end of each month, I import the entries into Day One.

[Jack Baty](https://baty.net/posts/2025/07/duplication/)

I do something similar, but instead of using Emacs, I use Drafts. Drafts has a nice [Monthly Journal Action](https://forums.getdrafts.com/t/tip-journaling-in-drafts/5803). Throughout the month, I write journal entries in Drafts, and then at the end of the month, I have an action that sends the Monthly Journal to Day One.

---

July 10, 2025, at 3:20:19 PM

Feeling bored the past few days, I’ve been tinkering with Sublime Text. Ultimately, it’s not something I plan to use.

---

July 9, 2025, at 10:52:17 AM

> I had a few chores and appointments today, but I still found time to think about how I might do things differently. Then I did some things differently. Then I went back to how I did things before.

[Jack Baty](https://baty.net/posts/2025/07/tuesday-july-8-2025/)

That sounds like how I might do things.

---

July 3, 2025, at 8:48:17 AM

Since I’m not renewing Plausible Analytics for ldstephens, I was considering migrating ldstephens from Netlify to Vercel for Vercel’s free analytics yesterday. However, I’ve decided to leave well enough alone today.

---

June 30, 2025, at 9:37:26 AM

This morning I'm playing around with Stage Manager in iPadOS 26. I'm setting up a writing stage with Drafts, Yoink, ChatGPT, and Safari.

When I'm on my iPad I'll write in Drafts, use ChatGPT to proofread, do my research in Safari, and keep track of clipboard history with Yoink.

---

June 29, 2025, at 10:16:26 AM

> While the iPad now gets much closer to the usability of a Mac, the Mac still wins out for a number of reasons:
>
> -  More powerful apps
> -  More usable on my lap (the iPad with Magic Keyboard feels less balanced)
> -  All the utilities on which I’ve come to rely
> -  Overall comfort and familiarity with the UI
> -  Lighter than the 12.9–inch iPad with Magic Keyboard

[Ben Lovejoy](https://9to5mac.com/2025/06/27/macbook-air-diary-ipados-improvements-havent-tempted-me-back/)

This is where I’m ending up.

---

June 27, 2025, at 5:11:13 PM

After the heat wave, a cool, cloudy day is more than welcome. 🌤 Current Weather: 70°F and Cloudy. Spent the better part of the day doing yard work.

---

June 26, 2025, at 11:59:10 AM

Update: The new version of the Notes page wasn’t functioning as intended, so I’ve reverted to the old version, which unfortunately lacks an RSS feed. I apologize for any inconvenience caused.

---

June 25, 2025, at 1:04:44 PM

**Default Activity**

[axxuy](https://axxuy.xyz/blog/posts/2025/defaultactivity/)

> You can overdo blogging, of course. You can overdo anything. But the way I see it, if you overdo anything, it’s better for it to be something that involves thinking and making something, rather than just passively consuming. So I like this better.

---

June 25, 2025, at 1:03:57 PM

**$10 Off at Fandango**

[Michael J. Tsai](https://mjtsai.com/blog/2025/06/24/10-off-at-fandango/)

> And non-notification ads are mixed in everywhere now: the services apps, System Settings, etc. (I also got the _F1_ ad as a banner _[within](https://wandering.shop/@jwisser/114738753169537565)_ the Wallet app.)[…] But this has been going on for years with no way to opt out. We’re long past the point where key system apps have become [nagware](https://en.wikipedia.org/wiki/Shareware#Nagware).

I also got the F1 ad as a banner within the Wallet app. Enshittification!

---

June 23, 2025, at 2:49:15 PM

iPadOS 26 Beta 2 was released this afternoon, so I installed it. For how I use my iPad, I don't see much of a change.

---

June 23, 2025, at 10:44:04 AM

My living on my iPad experiment is officially over. iPadOS 26 is still missing things that I depend on that are Mac-only. I'll continue to use it, which is for consumption and occasional writing.

---

June 20, 2025, at 2:17:26 PM

This morning, I encountered a few issues with the iPadOS 26 beta. Consequently, I had to switch to my MacBook to complete the project I was working on. I don’t blame the iPad; it’s just a beta.

---

June 15, 2025 at 02:32:24 PM

I’m contemplating living on my iPad throughout the iPadOS 26 beta period. Once the public release is available, I’ll make a decision about how the iPad will integrate into my computing lifestyle.

---

June 11, 2025, at 3:28:23 PM

I sorta came up with a way to see the activity of RSS readers by setting up a Netlify function listing user agents. What I'm looking for are the Reeder and NetNewsWire user agents. Got the idea from a Kev Quirk post. We'll see if it works?

---

June 10, 2025 at 05:49:48 PM

WWDC was yesterday. The changes coming to iPadOS 26 sound very interesting. So interesting that I may, for the time ever, install a developer beta so that I can experience what's new in iPadOS 26.

---

June 8, 2025, at 3:51:12 PM

Four hours of yard work today and I’ve got all the power tools. Riding zero-turn mower, power push mower, string trimmer, blower, and it still takes four hours every week. Yeah, the yard’s big. Three acres maintained, ten total, plus a trail we keep cleared around the property.

---

June 3, 2025, at 3:35:58 PM

I’m seriously considering a base model M4 MacBook Pro but I’m going to wait until after WWDC before pulling the trigger.

---

June 3, 2025, at 3:14:49 PM

I’ve been messing around with other apps out of boredom, thinking maybe they could replace what I already use. They can’t. I know what works! I should just stick with it and stop wasting time pretending otherwise.

---

May 28, 2025, at 5:10:13 PM

I’ve been tinkering with BBEdit today. With the assistance of ChatGPT, I developed some shell scripts and incorporated keyboard shortcuts to mimic the process of adding markdown syntax.

---

May 26, 2025, at 4:02:38 PM

The other day I decided to keep blog post ideas, write blog posts, and journal in MarkEdit instead of Drafts. Today I'm back to using Drafts, but I'm no longer archiving anything there.

---

May 21, 2025, at 3:38:33 PM

I’m thinking about how I search for and open documents. I have to start a search query somewhere—whether that’s Alfred, Drafts, DEVONthink, Finder, or HoudahSpot—and then I still have to open the document. With that in mind, there’s no real advantage to keeping all my archived documents in Drafts, since I can just as easily search for and open them with any of the other tools in my preferred Markdown editor.

---

May 15, 2025, at 2:59:40 PM

Since I started using Plausible Analytics, I’ve discovered that ldstephens still receives a fair amount of traffic from search, particularly Google Search. Therefore, I re-enabled the site on Google Search Console.

---

May 14, 2025, at 3:23:46 PM

Every day, I dread the possibility of breaking something in this 11ty project and being unable to fix it. To mitigate this risk, I’ve created a shell script that backs up this project to an external drive multiple times a day.

---

May 13, 2025, at 5:23:19 PM

AI Is Like a Crappy Consultant

> You should treat AI like an untrustworthy consultant.[…] AIs can find your syntax error 100x faster than you can.

[Luke Kanies ](https://lukekanies.com/writing/ai-is-like-a-crappy-consultant/)

---

May 10, 2025, at 1:43:04 PM

Last night, two more baby chicks died, bringing the total to four in less than a week. This is the first time we’ve ever lost baby chicks. We got this batch from a different supplier than usual. I can’t help but wonder if it’s a quality issue. Still, we went back to the same place and picked up four more today. Hopefully, these do better. We would have gone to our regular supplier, but they don’t have the breed we want.

---

May 9, 2025, at 2:01:14 PM

I canceled my Netlify analytics subscription today and received a refund. I’m continuing the Plausible free trial.

---

May 8, 2025, at 12:01:32 PM

I'm running analytics on ldstephens again, testing both Plausible and Netlify. Netlify doesn't block bots, so its stats are wildly inflated making them basically useless. Plausible blocks known bots, but some ad blockers filter it out, slightly understating the numbers.

---

May 6, 2025, at 10:20:24 AM

The runt of the baby chick didn’t make it. She was struggling yesterday. We rerouted the heat lamp to keep everyone warmer. We worked with her, giving her vitamin boosts, helping her eat and drink, but she just couldn’t fight this morning. We’re sad! Amazing how quickly they become pets that you love. RIP, little one.

---

May 4, 2025, at 5:15:44 PM

Baby Chics

Starting our third backyard flock:

-  3 [Lavender Orpington](https://www.getstronganimals.com/post/all-about-the-lavender-orpington-breed?srsltid=AfmBOooDF8AmJVNNVzXMNyG7uk8DD0IyyK1ppVhoDaRCR20ZkWOoXpln)
-  3 [Easter Eggers](https://www.getstronganimals.com/post/all-about-the-easter-egger-breed?srsltid=AfmBOoqgpYYoe5ReXf71VeDd4OWKu1lGmRu1DKYUSF8FazHK1e008xDG)

---

May 1, 2025, at 3:23:32 PM

I occasionally switch from Alfred to Raycast. When I do, I also run Keyboard Maestro for automation. But when I'm using Alfred, most of my automation is handled through its workflows, so I don't need Keyboard Maestro.

That's why I switch: I prefer Alfred over Raycast, but I like Keyboard Maestro better than Alfred for automation. Today I decided to stop switching. I'm sticking with Alfred and using Keyboard Maestro for automation. Each app gets to do what it does best.

---

April 26, 2025, at 10:37:05 AM

Script to run npm start in the terminal

-- Change this to your actual project path
set projectPath to "/Users/your-username/Path/To/Your/Eleventy/Site"

```
tell application "Terminal"
	activate
	do script "cd " & quoted form of projectPath & " && npm start"
end tell
```

---

April 21, 2025, at 9:56:41 AM

> Remember, anything can be a blog post. Not everything can be YouTube video, a podcast, or pithy quote for social media.

[CJ Chilvers](https://www.cjchilvers.com/blog/where-does-blogging-fit-in-your-newsletter-strategy/)

---

April 20, 2025, at 10:19:12 AM

Added some jogging intervals to my daily walks, figured getting the heart rate up couldn’t hurt.

---

April 17, 2025, at 3:19:36 PM

Every time I decide to write a blog post on my iPad I'm amazed at how much faster and accurate I type on the 11" iPad keyboard compared to the 13" MacBook Air keyboard. It's probably worth while doing more of my writing on my iPad.

---

April 15, 2025, at 8:56:56 AM

I made a small tweak to the site CSS yesterday, added some styling to block quotes.

---

April 12, 2025, at 1:57:25 PM

After tinkering with Todoist for a while, I’ve decided it’ll be my backup in case Things releases version 4 and it’s either a pricey upgrade or goes subscription. I’m done trying to make Reminders work.

---

April 2, 2025, at 10:21:08 AM

> I went to bed last night exhausted by overthinking everything I do. Correction, what’s exhausting is overthinking the minutiae and underthinking the important stuff. I'm overthinking things that are mostly solved problems with proper, simple solutions: email, RSS reading, blogging, taking notes, etc. I spend an inordinate amount of time playing with things when I should be using them to, you know, do things.

[Jack Baty](https://baty.net/journal/2025/03/19/overthinking-everything-again)

---

March 30, 2025, at 2:27:32 PM

File over app workflow

Drafts > save file to folder > index in Devonthink

---

March 25, 2025, at 1:56:45 PM

The rapid pace of AI developments is overwhelming, with new changes emerging almost daily. It’s simply impossible to keep up with them.

---

March 16, 2025, at 11:05:31 AM

> why write? like art i write not thinking about the reader but trying to compose my thoughts into some kind of cogent experience for me and bringing the reader along as sort of a secondary consideration.

[why write right](https://mrbrianpuck.wordpress.com/2025/03/15/why-write-right/) ​

---

March 16, 2025, at 11:04:56 AM

> It benefits literally everyone except Apple’s shareholders if people keep their devices for years longer. Durable technology is bad business. Apple, of course, built it’s name on quality, so they can’t make their products bad. They need to be good enough for the prices they command, but not so good that you keep them too long.

[Durable technology](https://gomakethings.com/durable-technology/)

---

March 15, 2025, at 10:23:28 AM

> Nothing feels fun right now. Most of the things I typically enjoy have become frustrating exercises.\[…\] It’s probably just another “trump-is-an-asshole” allergic reaction, but I’m finding it hard to shake.

[Jack Baty](https://baty.net/journal/2025/03/13/today/)

---

March 7, 2025, at 9:57:48 AM

> getting recognized as a blogger these days is rarely going to work. People are increasingly consuming different types of content these days, and this is largely due to the way AI is changing the way we interact with the web.
>
> That said, having a blog for thinking out loud is still the best way to learn and then “report” it, even if we’re the only ones reading it.

[Zsolt Benke](https://decoding.io/2025/02/read-its-still-worth-blogging-in-the-age-of-ai/)

---

March 4, 2025, at 8:37:58 AM

> What I want to do is write. No worrying about who’s reading or what they think. Just me, my thoughts, and the web.

[fLaMEd, Blogging For The Hell Of It](https://flamedfury.com/posts/blogging-for-the-hell-of-it/)

---

February 25, 2025, at 3:47:42 PM

I've tried to use iA Writer so many times, but I just can't stick with it. The app is way too opinionated and keeps forcing me to work in its own rigid way. I'm constantly fighting against how it wants me to do things.

---

February 7, 2025, at 1:38:25 PM

I’m wondering why I keep archives in Drafts for text that gets saved as files in folders elsewhere. It serves no purpose.

---

February 4, 2025 at 9:53:06 AM

Apple Notes on iOS 18 now has a new feature called Recent Notes. It lets you quickly jump between the last 10 notes you looked at. This makes it much easier and faster for people with lots of notes, as you don’t need to dig through all your folders.

To access this feature, tap the three-dot menu in the top-right corner of the app. You’ll see a Recent Notes option. Tap it to view the last 10 notes you checked out.

[Source](https://9to5mac.com/2025/02/03/apple-notes-recently-got-a-power-user-feature-ive-long-wanted/)

---

February 5, 2025, at 9:34:29 AM

> All of this is to point out that a loss of trust in society — trust in government, trust in institutions, trust in each other — is the cause of a break down and, if left uncorrected, end to that society. Period. There is no “but”. You can not have a society without it. Society rises and falls on the strength of it.
>
> Consider where we are as a nation — a people — today and make of this fact what you will.

[Patrick Rhone](https://www.patrickrhone.net/trust/)

---

January 24, 2025, at 9:15:54 AM

> I’ll start sounding like a broken record but, at this point, I don’t care: social media was and still is a mistake. Enough people all bunched together in the same space with the ability to quickly interact with each other will produce more harm than good. And no, decentralising this crap won’t make it better. You can lie to yourself and pretend it will, but it won’t. But hey, I’ll be happy to be proven wrong.

[Manu](https://manuelmoreale.com/modern-discourse)

---

January 22, 2025, at 9:20:21 AM

> You’re either going to work for an AI or have an AI work for you. Which would you prefer?

[Seth’s Blog](https://seths.blog/2025/01/trusting-ai/)

I chose to have AI work for me.

---

January 20, 2025, at 2:52:22 PM

It snowed here again last night and it’s fucking cold. As I write this, it’s about time to take Trix out for her afternoon walk and it’s only 25° and feels like 13°. We have three more days of this Arctic weather. I like the cold weather. Getting all bundled up in layers of my winter clothes.

---

January 17, 2025, at 5:34:58 PM

I detest posting political content on my blog, but this certainly falls under the tech category.

Emma Roth

> Sens. Elizabeth Warren (D-MA) and Michael Bennet (D-CO) are putting pressure on big tech firms to explain their motives for donating to President-elect Donald Trump’s inauguration fund. In letters to Amazon, Apple, Google, Meta, Microsoft, OpenAI, and Uber, the lawmakers express concerns about the companies making contributions to “avoid scrutiny, limit regulation, and buy favor.”

I think they call it kissing ass!

---

January 17, 2025, at 5:36:57 PM

> OpenAI on Tuesday announced a new feature coming to ChatGPT, which will turn the chatbot into a reminder app. Called “Tasks,” the feature will let users ask ChatGPT to remind them about their tasks and even create periodic alerts for specific situations.

[Filipe Espósito](https://9to5mac.com/2025/01/14/chatgpt-reminder-tasks/)

That ought to be interesting?

---

January 15, 2025, at 10:41:05 AM

> A 28-year-old woman with a busy social life spends hours on end talking to her A.I. boyfriend for advice and consolation. And yes, they do have sex.

[Kashmir Hill, writing for The NY Times](https://www.nytimes.com/2025/01/15/technology/ai-chatgpt-boyfriend-companion.html)

This is some crazy shit!

---

January 10, 2025 at 11:25:28 AM

> Abandoning Alfred for Raycast was hard, and it even took me two tries because it felt unthinkable, but Raycast is really good and wonderfully connected to other things I use.

[Matt Stein](https://mattstein.com/thoughts/default-apps-2023/)

I think I need to try again.

---

January 8, 2025 at 3:37:52 PM

Ops! It’s my 80th Birthday today!

I’m thinking about where I write blog posts. I usually do it in Drafts, but sometimes I think I should do it in iA Writer instead. It’s a more distraction-free environment.

---

January 8, 2025 at 2:04:13 PM

> Be A Property Owner And Not A Renter On The Internet.\[…\] My job is not to get every single person to build their content outside the popular networks but rather encourage those that were on the fence and able to make the jump into owning their own internet property rather than rent the space from someone who is not invested in their success.

[Den Delimarsky](https://den.dev/blog/be-a-property-owner-not-a-renter-on-the-internet/)

---

January 7, 2025 at 2:53:41 PM

> I’m rethinking my blogs and websites …
>
> Yes, I know, it’s dangerous to go down this road. But I’ve decided not to pander to what everyone else wants, but what I want. And what I want is … everything in one place.
>
> We will see how this works out.

[Alexandra Wolfe](https://alexink.ca/2025/01/03/im-rethinking-my-blogs-and.html)

---

January 7, 2025

> Anyway, I’m glad I got off Twitter, Facebook, Instagram and mastodon. You can quit. It’s difficult at first, and inconvenient always, but I can unequivocally state that my life is better without them.

[Dave Rogers](https://nice-marmot.net/Archives/2025/January_2025.html#note_2621)

Excellent fucking advice!

---

January 6, 2025

Rhoneisms

> Opinions are like assholes. Everyone has one. It doesn’t mean you have to share yours or be one.

[Patrick Rhone](https://www.patrickrhone.net/15449-2/)

---

January 6, 2025

This morning, I got out early for my walk, hoping to beat the start of the snowstorm that’s bearing down on us. Well, I almost got it finished before the snow started falling.

---

January 4, 2025

After my fall down the basement stairs the other day, I decided that I need to work on improving my balance. Falling is problem when you’re a senior. Lisa encouraged me to start doing yoga. Today was my first workout. It made me realize how shitty my balance is!

---

December 31, 2024

It’s on my mind again–the constant battle between my MacBook and iPad. Why can’t I just accept that I can use both? I can pick whichever one suits me in the moment. There’s no need to choose just one or the other.

---

December 27, 2024

Flip flopping on my task manager again. Back to Things 3 from Reminders/GoodTask.

---

December 21, 2024

It’s the first day of Winter, and we woke up to snow this morning. About 2 inches. Knowing that it was going to snow overnight, I was curious about how Trix (our dog) would like it or if she would. She loved it. It was fun to watch her run around, jump up and down, and eat the snow.

🌤 Current Weather: 29°F and Windy

---

December 20, 2024

“I’ve become overwhelmed as a result of my never-ending urge to tinker (combined with boredom).”

[Jack Baty](https://baty.net/journal/2024/12/19/today/)

---

December 20, 2024

“writing is thinking. In fact there’s a kind of thinking that can only be done by writing.\[…\] If you’re thinking without writing, you only think you’re thinking.”

[Paul Graham](https://paulgraham.com/writes.html)

---

December 18, 2024

I'm in the process of migrating all the blog posts from 2023 to here.

---

December 15, 2024

A couple of weeks ago we retired our tired Keurig. In its place we bought a Ninja Espresso and Coffee Barista System. We’re enjoying brewed coffee and the occasional espresso.

---

December 14, 2024

Site Analytics: I don't have them on this site, and I don't need them because knowing won't make a difference. The fact that I don't know them actually makes me feel more comfortable with what I'm going to post.

---

December 9, 2024

One of my digital friends is a big fan of EMACS, so I decided to watch a beginner’s guide in order to gain a basic understanding of what it is. Looks complicated with a huge learning curve.

---

December 4, 2024

My tech stack plan for 2025 is files over apps and to use non-subscription apps where possible.

---

December 4, 2024

> File over app is a philosophy: if you want to create digital artifacts that last, they must be files you can control, in formats that are easy to retrieve and read. Use tools that give you this freedom.
>
> File over app is an appeal to tool makers: accept that all software is ephemeral, and give people ownership over their data.

[File over app — Steph Ango](https://stephango.com/file-over-app)

I’ve been thinking about this a lot lately.

---

December 3, 2024

What a novel idea: The Consumer Financial Protection Bureau (CFPB) proposes stricter regulations on data brokers, requiring them to adhere to the Fair Credit Reporting Act (FCRA). This would restrict brokers from selling sensitive data, like Social Security numbers, unless for legitimate purposes (e.g., credit eligibility). The move aims to protect against identity theft and scams, ensuring brokers follow consumer protection laws similar to credit bureaus. It may also reduce the scale of data sales, forcing some brokers out of business. The proposal has broad support despite not addressing data breaches directly. Read more: [9to5Mac](https://9to5mac.com/2024/12/03/data-brokers-may-be-banned-from-selling-your-personal-data-without-good-reason/).

---

November 29, 2024

> Whenever I change blogging platforms or domain names or simply post to several places, I feel a twinge of guilt. How will my “audience” feel about the changes? Does it confuse things?\[…\] I don’t get a lot of traffic, but it’s also not zero traffic, so I feel some responsibility. But why? I am not writing for money or influence or popularity. I write to better understand my thoughts, and sometimes share the result. I write so that I have a record of those things. I write, almost entirely, for me.\[…\] In that light, I shouldn’t need to worry about whether my RSS feed is consistent or if people need to follow me in too many places. I don’t want to be a dick about it, but c’mon, it’s an unimportant personal blog by some nobody on the internet. Let’s not overthink it.

[Jack Baty](https://baty.net/2024/07/who-am-i-responsible-to-here/)

---

November 26, 2024

I gave up on Raycast + Keyboard Maestro and I’m back to Alfred as my launcher.

---

November 23, 2024

I already deleted Ulysses and requested a refund. I forgot how poorly it handles markdown and code.

---

November 23, 2024

I’m fucking crazy! I just installed [Ulysses](https://ulysses.app/) and renewed my subscription for a year. Like it or not it’s a great writing app.

---

November 22, 2024

Switching launchers on my MacBook from Alfred to Raycast. I’m also configuring Raycast to replace some of my Keyboard Maestro macros.

---
