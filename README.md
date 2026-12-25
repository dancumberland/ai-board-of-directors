<p><picture>
  <source media="(max-width: 600px)" srcset="assets/banner-phone.svg">
  <img src="assets/banner.svg" width="840" alt="Board of Directors.  Five AI advisors argue about your decision and vote twice.  Five yellow suns sit behind a long table.">
</picture></p>

You bring a hard decision to five AI advisors, and they argue about it and vote.  Then they read each other's arguments and vote again.  You get one next step, and the reasons behind it.

I built the first version for my own decisions.  I ran one of my LinkedIn posts past it, and all five advisors voted "conditional," which is a yes with a condition.  Then they started arguing about the first line.

It's free, and you don't need to know how to code.

## How a meeting works

<p><picture>
  <source media="(max-width: 600px)" srcset="assets/rounds-phone.svg">
  <img src="assets/rounds.svg" width="840" alt="A board meeting.  In round one, each advisor answers alone, then votes.  In round two, they read the other answers, argue, and vote again.  The Skeptical Finance Chief votes &quot;no,&quot; then &quot;if.&quot;  The Customer&#39;s Advocate votes &quot;yes&quot; both times.  The Hands-On Operator votes &quot;no&quot; both times.  The Long-View Strategist votes &quot;yes&quot; both times.  The Careful Tester votes &quot;if&quot; both times.  The summary gives you one next step, the reason for it, and what it costs if the board is wrong.">
</picture></p>

Each advisor votes yes, no, or conditional, which the picture shows as "if."  With a conditional vote, the advisor has to name the condition.  The summary comes at the end, and you can read it first if you're short on time.

## Who's on the board

- **The Skeptical Finance Chief** asks what happens to your cash if this takes twice as long and earns half as much.
- **The Customer's Advocate** asks who has already asked for this, and what they did next.
- **The Hands-On Operator** asks who would do the work, and what that person would have to stop doing to make time for it.
- **The Long-View Strategist** asks where this puts you in three years.
- **The Careful Tester** asks for the cheapest way to find out if you're wrong.

Each advisor also has a blind spot, so the others have something to disagree with.

## Run your first meeting

### In an AI chat

This takes about a minute to set up.  It works in Claude, ChatGPT, and other AI chats that let you paste a long message.

1. Open [board.md](board.md) and copy all of it.  On GitHub, the button with two overlapping squares, at the top right of the file, copies it in one click.
2. Paste it into a new chat.  The app may show it as an attached file, and that works too.
3. In the same message, type the decision you're facing, and send it.
4. The board says your decision back to you, and it may ask a few questions.  Fix anything it got wrong, or reply "yes" to start the meeting.

The meeting can take several minutes.  If you're short on time, ask for "a quick vote," and the board will run only the first round.

### In Claude Code or Codex

If you don't already use one of these, the chat steps above are easier.  In Claude Code, each advisor works separately, so none of them sees what the others wrote until round two.  In Codex, one AI writes for all five advisors, the same as in a chat.  In tests with the AI that free ChatGPT accounts use, it made more mistakes than Claude Code did.  It sometimes got a number wrong, or stopped before the meeting began.

1. On this page, click the green **Code** button, then **Download ZIP**.
2. Open the ZIP file to unpack it.  On Windows, right-click it and choose **Extract All**.  You'll get a folder called `ai-board-of-directors-main`.
3. Open Claude Code, or open the ChatGPT app and choose **Codex**.  Start a new session and choose that folder.  If there's another folder with the same name inside it, choose the inner one.
4. Type `/board` in Claude Code, or `$board` in Codex, followed by your decision.
5. When the board says your decision back, fix anything it got wrong, or reply "yes" to start.  If the meeting doesn't start, type "hold the whole meeting now," or go back to step 3 and start a new session.

If it says `/board` isn't installed or can't be found, you've probably opened the wrong folder.  You want the one with `board.md` directly inside it.

In Claude Code, a full meeting runs each of the five advisors separately in both rounds.  That's ten AI helpers, so it can use ten times as much of your plan as an ordinary question, or more.

## What to tell the board

The board needs to know what you're deciding, what your options are, what limits you have, and which way you're leaning.  For example:

> I own a two-person dog grooming shop.  We're booked three weeks out.  I could hire a third groomer for about \$3,800 a month, or raise prices 15 percent and stay small.  I have \$20,000 saved, and I don't want to work more than 45 hours a week.  I'm leaning toward hiring.

If you leave something out, the board will ask.

You can read [the whole meeting about that dog grooming shop](examples/dog-grooming-shop.md).  It's a made-up shop, and the board wrote everything you'll read in the meeting.

## Change the board

The easiest way is to ask your AI.  Try "Swap the strategist for someone who thinks like a school principal."

You can also edit [board.md](board.md) in the copy you downloaded.  It's in plain language, and each advisor has five lines: how they think, what they protect, where they go wrong, how they talk, and the first question they ask.

## Before you act on it

- The same AI is behind all five advisors, even when they work separately, so they can all vote the same way and still be wrong.
- The board can get numbers wrong, so check any number it uses before you rely on it.
- The board won't vote on a medical, legal, or tax question.  It can help you write your questions for a professional.
- What you type goes to the company that makes the AI you're using, the same as in any other chat.  Leave out names and anything private.
- In Claude Code or Codex, you can save your meetings to a folder called `decisions`.  Codex also keeps a draft of the latest meeting there.  If you share this project with anyone, or put it on GitHub yourself, take that folder out first.

## About me

I'm [Dan Cumberland](https://dancumberland.com/), and I help leaders and their teams learn to use AI.  I write [a newsletter](https://dancumberland.com/newsletter/) about what I see inside companies as they put AI to work.  I also made an AI [strength coach](https://github.com/dancumberland/strength-coach), which remembers your workouts and writes the next one.

You're welcome to use this, change it, and share it.  It comes with the [MIT license](LICENSE).

<p><a href="https://dancumberland.com"><picture>
  <source media="(max-width: 600px)" srcset="assets/footer-phone.svg">
  <img src="assets/footer.svg" width="840" alt="Made by Dan Cumberland.  See more at dancumberland.com.">
</picture></a></p>
