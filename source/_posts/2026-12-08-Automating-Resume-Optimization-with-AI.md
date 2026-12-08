---
title: Automating Résumé Optimization with AI
date: 2026-12-08T13:55:13-0600
modified: 2026-12-08T15:18:42-0600
tags:
    - programming
    - webdev
---

## The Problem

You're looking for a new job. You've been sending you résumé out to so many companies, but getting nothing back. Sometimes, even, you get a rejection letter in less time than is humanly possible to actually read your résumé.

So, you've been told, the problem is that you need to optimize your résumé for the particular job. You've been told that Application Tracking Systems (ATS) are scoring your résumé based on keywords from job application, and if you don't cram enough keywords in, your score will be so low, hiring managers just won't give you a chance.

But, figuring out how to optimize your résumé is no simple matter. There are websites that can help, but even then, it's time consuming. You still want to send out as many résumés as you can.

## First Solution

Maybe AI can help you. Ask ChatGPT to help you optimize your résumé. That seems to help a lot. You're actually getting a couple interviews now. It's still a bit slow and tedious. ChatGPT might not format the PDF correctly, so you have to save the text from ChatGPT back to your word processor, and save your PDF from there.

Even still, this is a vast improvement.

## My Solution

I started by recognizing that I had my résumé in two places. First, in Google Docs, where I saved my PDF from. And second, on [my website](https://danielrayjones.com/web/). I was maintaining two copies of the same information, and sometimes one became out of date. And, whenever I learned some new change that would help my résumé, I'd have to change it in both places. So, the first change was to have only one résumé. So, at the beginning, I used my website as my source of truth, I added a print stylesheet, so that I could print to PDF from my browser.

That solved one bottleneck.

The next bottleneck was switching contexts. Now that my résumé was strictly in HTML and Markdown, I needed to transfer the changes from the chatbot I was using (sometimes ChatGPT, sometimes Gemini) back to my code, build my site locally, and then print the PDF.

Then I realized I had the toold I needed already. I had started using [opencode](https://opencode.ai/) as a local coding agent from time to time. Maybe I could use it directly to help me optimize my résumé. I gave it a try. I saved a job description into my local repository for my website, and I started a new OpenCode session, instructing the LLM something like, "I'd like you to help me optimize my résumé for a job. The job description is in a file called job-description.txt. Please optimize my résumé for ATS systems."

It worked really well.

Over time, I built up this process so that my local repository serves as my full base for applying to new jobs. I'm not actively looking right now, but, every once in a while, I'll come across a job posting, and now the process is nice and easy.

## My Current Process

I created two slash commands for opencode specifically for my repository. One called "res-opt" says:

> I'd like you to help me optimize my resume for a particular job. The job description is found in the `job-description.txt` file in the root of the project. Please make changes to optimize my resume for ATS systems, and to highlight my experiences which coincides with the job requirements.

The other, called `cover` says:

> Please write a cover letter for this job, and put it in a file called `content/cover-letter.md`.

So, when I come across a new job that seems interesting, first, I create a new branch, which I name according to the application progress. It's named something like `jobs/in-prog/company/job-title`. "in-prog" tells me that I haven't sent my résumé yet.

I save two files to the root of the repo. First is `job-description.txt` into which I copy the important parts of the job description. The second is `job.url` which just has the URL to the application page, for when I'm ready to come back to it.

If I'm not at my computer (which I'm usually not when I come across a new job), I do this by logging into my main computer through SSH.

Once I've done this, I start a new OpenCode session. If I'm at my computer, I just run `opencode` from my terminal. If I'm not at my computer, I open up [OpenCode Mobile](https://github.com/alvarolorentedev/opencode-mobile) on my phone or tablet, and start a new session there. It connects to my computer, so it's the same as if I had started the session from my terminal.

I then type /res-opt, and OpenCode uses my prompt from above, and immediately starts working. It makes tweaks to the wording, and sometimes layout. It even regenerates the PDF (I'll discuss that below) and checks the layout within the PDF itself. Once everything looks good, I save the generated PDF to my desktop.

I then run /cover, and it writes a cover letter specially tailored to the job description, which I can open in my local server at http://localhost:PORT/cover-letter/ and print to PDF from there if I need it. (Next step will be to automate that PDF generation as well, which will be easy).

## Additional Tools

I use [Taskfile](https://taskfile.dev/) as a task runner. I have a few tasks which my agent, or myself (usually through SSH on my phone, if working remotely) can run to simplify the process. `task serve` runs a hugo server in the background. `task kill` stops that background process. `task pdf` generates the pdf using headless Chromium to "print to PDF" automatically.

## The Code

The repository for my site is [on Codeberg](https://codeberg.org/danjones000/danielrayjones). I don't push my job branches. Those are only saved locally. But all the important information is in my prod branch.

My [AGENTS.md](https://codeberg.org/danjones000/danielrayjones/src/branch/prod/AGENTS.md) file gives general instructions to the agent, which OpenCode automatically includes in the context. And, [my slash commands](https://codeberg.org/danjones000/danielrayjones/src/branch/prod/.opencode/command) are simple markdown files. Finally, my [Taskfile.yml](https://codeberg.org/danjones000/danielrayjones/src/branch/prod/Taskfile.yml) marks out the tasks which I or my agent can use.

## Final Thoughts

The process is pretty seamless now. I can easily do it all from the comfort of my couch, and each résumé doesn't take very long. My static site generator is [hugo](https://gohugo.io/), but any SSG should be able to be used with this process. And while I use opencode for my AI agent harness is OpenCode, these instructions should be mostly adaptable for other agent harnesses. The most difficult part might be finding an LLM that does the work really well. Currently, I'm using OpenCode's free model, [Big Pickle](https://www.danfry.net/blog/what-is-big-pickle-llm-stealth-reasoning-model/), mainly because it's free, and I don't have to worry about a limit on free tiers. It's working pretty well for me right now. But, you may want to try a number of different models to decide which works best for you.

Mostly, I'd love to hear suggestions for improvements. Anybody else trying something similar? Let me know.
