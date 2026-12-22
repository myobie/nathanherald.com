---
title: "How we built Wxnderlist in 3 and ½ weeks"
date: 2026-12-21T16:53:30+01:00
description: "Thirteen years after working on a to-do list app we loved, Julius and I brought it back…"
---

I’ve been wanting to do this for a long time and I finally just sat down to do it. We now all have little coding gods in our pockets, so I figured “how hard can it be?” 😅

I’ve written a bit of history first, but you can skip it and [go straight to the 3.5 week timeline](#timeline).

## History

13 years ago I moved to Berlin to work on a [to-do list app](https://en.wikipedia.org/wiki/Wunderlist). We were around 60 people at that time. They had previously released version 2 which had some technical issues but still was beloved by millions, and they were planning a version 3 to iron out the kinks. So I came to help get the data sync and related issues solved.

We were all hands on deck and completely rewrote the backend servers + the data storage, data sync, invite flow, and more inside each of the native clients (Mac, iOS, Windows, Android, and Web were all discrete teams of 3+ people). Plus this was the big iOS 7 redesign time, so iOS was really a huge rewrite. This big rewrite took at least 13 months, from what I can remember. We were based in an apartment building which was fun, like iOS was in one apartment upstairs while “backend” was on the ground floor. It was a fun way to organize the teams.

We worked for 2 or 3 months not really knowing how to solve “incremental sync.” The app teams were just doing a full download of all the data every time. The incremental version was *coming soon* even tho we didn’t have an idea how, we just kept optimistic we’d figure it out. We were a [Rails](https://rubyonrails.org) shop and Rails had recently added [Russian doll caching](https://guides.rubyonrails.org/caching_with_rails.html#russian-doll-caching) and my friend and colleague Ben suggested we do “matryoshka sync” for incrementally syncing. This turned out to be the answer.

Rails had a “touch” DSL for ActiveRecord and so we implemented “touches” up the tree of our entities: subtask → task → list → members → users.

Then to check for changes, you can see if your user had “been touched” (I know, I know), if it had, check your memberships, then those lists, then tasks, etc.

This worked really well.

We had many more months of work and issues, we had to do lots of load testing, we broke our system in every possible way before we launched it publicly, then version 3 launched and it luckily was a success. Eventually we got the attention of Microsoft and they bought the startup. This all happened very quickly.

I remember many times seeing people at cafés or on the U-Bahn using it to plan stuff together. There’s nothing like seeing people loving what you’ve made to do cool stuff together.

Also, I like this touches up, sync down design and I’ve always wanted to document it in code at some point so there is a great example of it out in the wild...

And I like the simplicity of the app, the fact that it’s simply about making lists, it isn’t trying to nag me to get things done. Gorgeous and simple. There isn’t really an app like that anymore...

How hard could it be to just bring it back?

And how can it live forever this time? Last time it was sold, and then shut down – how can I make that impossible this time?

---

<h2 id="timeline">Timeline</h2>

<figure class="wx-timeline">
<pre><span class="wx-tl-cmd">$ wx timeline --from 2026-11-26</span>
<span class="wx-tl-quiet">From build plan to App Store in 25 days</span>
<span class="wx-tl-rule">- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -</span>
<span><span class="wx-tl-date">2026-11-26</span>  [<span class="wx-tl-mark">#</span>.........................]  initial plan and build</span>
<span><span class="wx-tl-date">2026-11-29</span>  [...<span class="wx-tl-mark">#</span>......................]  brunch with Julius</span>
<span><span class="wx-tl-date">2026-12-02</span>  [......<span class="wx-tl-mark">#</span>...................]  server's first email</span>
<span><span class="wx-tl-date">2026-12-04</span>  [........<span class="wx-tl-mark">#</span>.................]  first TestFlight build</span>
<span><span class="wx-tl-date">2026-12-09</span>  [.............<span class="wx-tl-mark">#</span>............]  beta link to friends</span>
<span><span class="wx-tl-date">2026-12-12</span>  [................<span class="wx-tl-mark">#</span>.........]  load test: 20,000 connected</span>
<span><span class="wx-tl-date">2026-12-16</span>  [....................<span class="wx-tl-mark">#</span>.....]  open sourced</span>
<span><span class="wx-tl-date">2026-12-18</span>  [......................<span class="wx-tl-mark">#</span>...]  version 1.0 builds</span>
<span><span class="wx-tl-date">2026-12-19</span>  [.......................<span class="wx-tl-mark">#</span>..]  submitted for review</span>
<span class="wx-tl-now"><span class="wx-tl-date">2026-12-21</span>  [.........................<span class="wx-tl-mark">#</span>]  approved and released</span>
<span class="wx-tl-rule">- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -</span>
<a class="wx-tl-quiet" href="https://apps.apple.com/app/wxnderlist/id6844573358">&gt; 10 milestones, status: live on the App Store</a></pre>
</figure>

<style>
.wx-timeline { margin: 1.5em 0; }
.wx-timeline pre { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: 0.85em; line-height: 1.7; background: none; border: 0; padding: 0; overflow-x: auto; }
.wx-timeline .wx-tl-cmd { font-weight: 600; }
.wx-timeline .wx-tl-quiet, .wx-timeline .wx-tl-date, .wx-timeline .wx-tl-rule { opacity: 0.65; }
.wx-timeline a.wx-tl-quiet { color: inherit; text-decoration: none; }
.wx-timeline a.wx-tl-quiet:hover { text-decoration: underline; }
.wx-timeline .wx-tl-mark { color: #2f7de1; font-weight: 600; }
.wx-timeline .wx-tl-now { font-weight: 600; }
.wx-timeline .wx-tl-now .wx-tl-date { opacity: 1; }
</style>

- **Nov 26, 9:29:** first dictation to Claude Code: “I used to work on a to-do list app, and I want to actually fully recreate it…” for iPhone, Mac, web and maybe Android, plus the server
- **Nov 26, 9:32:** a very long dictation on how the old app stored and synced data, reciting everything I can remember
- **Nov 26, 16:22:** first commit, “Initial design docs and Phoenix scaffold”, then I did a long plan mode with Opus 5.5 and set it off to the races.
- **Nov 29, 11:00:** brunch with [Julius](https://www.threads.com/@julius.yanik); I hadn’t had time to test the Wxnderlist apps so I quickly loaded the iOS build on my phone and then I showed him the iOS app and it worked over [Tailscale](https://tailscale.com) to the server on my Mac. Julius got nerd sniped by it, we worked for at least 4 hours at his place on some more refined designs. That evening I registered wxnderlist.app and Julius shared his first UI exploration as a Claude design artifact.
- **Nov 30:** Julius shared the app icon exploration, this really made me motivated to make this real
- **Dec 2:** server sent its first email
- **Dec 4:** first TestFlight build; started tracking Wx work in Wx; Julius made a coming soon page
- **Dec 5:** I created a shared Wx folder (shared folders!) and a Work list to share with my agent and Julius; Julius started the Design list
- **Dec 9:** beta link to a few friends, first outsiders using the iOS TestFlight and macOS beta
- **Dec 10:** Julius started a Feedback list for testers
- **Dec 11–12:** load testing on production; one server held about 20,000 connected people (half of them idle), and about 12,000 synced correctly with half of them creating, completing and commenting every minute
- **Dec 16:** open sourced in a fresh repo; first self-hosters that evening
- **Dec 17:** App Store list for what was left to get this thing into the store
- **Dec 18:** Bumped the version from 0.1 to 1.0
- **Dec 19, 9:13:** submitted for review 🙏
- **Dec 21, 00:48:** approved 🎉
- **Dec 21, around 8:20:** [released](https://apps.apple.com/app/wxnderlist/id6844573358) 🚢
- 22 days from domain to release

Basically I started with one long dictation to Opus with all I could remember about the domain entities, the sync, the information architecture, the way invites worked, the way we worked, the way we had native clients for every platform, how those worked, etc and it worked for a day and a half and popped out a working [Elixir/Phoenix](https://github.com/phoenixframework/phoenix) server + web, Mac, and iOS apps. I loaded the iOS app onto my phone to show [Julius](https://www.threads.com/@julius.yanik), my friend and colleague who I worked with both at Wunderlist and Shareup/new.space, and he was astounded and nerd sniped and wanted to help make it really special, to get the design just right. 

And so that’s what we’ve done together for the last few weeks. We’ve worked on it when we had time, we’ve kept it fun, and it all happened way more quickly than either of us imagined possible.

And while there is still a lot to do, we are proud of what we’ve accomplished so quickly. There are still lots of bugs and annoyances. The coding agents don’t solve every problem for you. But they do make it possible for you to root out and solve every issue if you put in the time and sweat.

To keep it alive forever: it is [fully open source](https://github.com/myobie/wxnderlist), MIT FTW, and self-hostable. I run a production service you can use for free that has limits on file sizes and stuff. Run your own, and you set the limits. We’ve added a tip jar in the iOS app, if you want to support us and/or the service.

And it isn’t *exactly* like the old app, because times have changed, we have freaking Liquid Glass now…

So I’ve tried to just imagine **what if we had kept working on it all this time, where would it be today?** How would it work, and what would it look like?

And so that is how we’ve decided to answer the hard questions of what to keep the same vs what to maybe change. If you disagree with any of our decisions, then please email <support@wxnderlist.app> anytime. It comes directly to me.

The app is very full-featured already, so the next couple weeks are all about polish, nailing every animation, every icon, every screen, every little thing.

Here are some screenshots of the app as it is today:

<img src="blog-iphone-trio.png" alt="Wx on iPhone: a shared Home list, a to-do's page with notes and subtasks, and Today">

<img src="blog-ipad-mac.png" alt="Wx on iPad and Mac: the Lisbon in May list with Book the flat in Alfama open">

## But like how?

If you are wondering *how* we’ve managed to build it this quickly, it’s simpler than you think.

I have one Claude Code session named `wx` and that is all I have used. It wrote the server, the apps, deployed the server, pushed TestFlight builds, etc. I use remote control and talk to it from my phone as I’m walking, doing errands sometimes. We also can assign my agent todos in Wx now, so a lot of the last week and a half’s work has been just adding tasks in Wx and assigning it and watching it check them off as it goes. I’m not using PRs, straight to main. The testing has a time budget, can’t be more than 10 mins for a full run. Then we have a twice daily “big run” that is allowed to do slower UI testing, etc, that takes about 70 minutes each time. I’ve set up a secure way for the agent to be able to push a new TestFlight build without having access to my actual keys so it really can manage the process itself.

What I can remember about Julius’s setup (I’ll ask him if this is right/wrong) is he started using that beta “Projects” feature in Claude Code, so he has one project that spawns off many threads. We’ve used Claude design artifacts a lot, but I also know he’s used pen.dev, Figma inside ChatGPT, and more tools for different things like icons, refinements, etc. It’s also sometimes easier to just record a screen recording video of an issue or idea and then just give that to Opus and let it cook.

We’ve been working in a very uncoordinated way. I have one example I can share where I added back/forward buttons to the Mac app. Julius didn’t like them so he removed them. They were ugly, so I wasn’t surprised. I put them back in a nicer way, and so far he’s left them. We never actually talked about this. We just both are shipping every day whatever we want, and we are using the app every day. Wx is now where my Chores list lives, each project I’m working on has a list + agent so I can assign it work, I have a few shared lists with friends… we are so back.

Coding agents give us an opportunity to take back control. If a large company decides to shut something down, we can now bring it back. If some software won’t let us do something, we can now work around that. If some hardware is trying to lock us out for some dumb reason, we all now have a competent hacker on staff ready to go.

We should all benefit from this new technology, and I’m excited to see all the ways we can all use this to take back some control and agency for ourselves.

What do you think?
