# How to update your website

Your website lives at **https://drnurdianaabidin.github.io**

This guide explains, step by step, how to add new work, look at the site on your own computer before anyone else sees it, and publish your changes. You do not need to know any code.

**Contents**

1. [How the site is organised](#1-how-the-site-is-organised)
2. [Add a new piece of work](#2-add-a-new-piece-of-work)
3. [Preview the site on your computer](#3-preview-the-site-on-your-computer)
4. [Publish your changes](#4-publish-your-changes)
5. [Change the categories in a section](#5-change-the-categories-in-a-section)
6. [Replace your CV and portrait](#6-replace-your-cv-and-portrait)
7. [Change your details and remove placeholder highlighting](#7-change-your-details-and-remove-placeholder-highlighting)
8. [Photos and videos](#8-photos-and-videos)
9. [Home page figures, timeline, illustrations and research panels](#9-home-page-figures-timeline-illustrations-and-research-panels)
10. [Making changes on the GitHub website instead](#10-making-changes-on-the-github-website-instead)
11. [Setting up your computer (once only)](#11-setting-up-your-computer-once-only)
12. [Using your own domain later](#12-using-your-own-domain-later)
13. [Limits and privacy](#13-limits-and-privacy)
14. [If something goes wrong](#14-if-something-goes-wrong)

---

## 1. How the site is organised

You will only ever need to touch these files and folders:

| What | Where |
| --- | --- |
| Your name, email, affiliations and other details | `src/settings.yaml` |
| The four sections and their categories | `src/sections.yaml` |
| Academic work | `src/content/academic/` |
| Research work | `src/content/research/` |
| Community work | `src/content/community/` |
| Industry work | `src/content/industry/` |
| Blog articles (see BLOG-GUIDE.md) | `src/content/blog/` |
| Blog title, introduction and topics | `src/blog.yaml` |
| Your biography and portrait | `src/content/about/` |
| Your academic CV (PDF) | `public/documents/Nurdiana_Zainol_Abidin_Academic_CV.pdf` |
| Postgraduate supervision on the Academic page | `src/supervision.yaml` |
| The career timeline on the About page | `src/timeline.yaml` |
| The drawings used across the site | `src/assets/illustrations/` |
| A blank template for new work | `templates/new-work/` |
| A template for a new blog article | `templates/new-blog-post/` |
| The picture shown when someone shares a link to your home page | `public/og-default.jpg` |

**Each piece of work is one folder.** Inside the folder there is a text file called `index.md` and the photos for that piece of work. For example:

```
src/content/research/2026-sarcopenia-screening/
    index.md        the words
    cover.jpg       the main photo
    photo-1.jpg     extra photos for the gallery
    clip.mp4        a short video (optional)
```

The folder name becomes the web address of the page. The example above appears at
`https://drnurdianaabidin.github.io/research/2026-sarcopenia-screening/`

**The blog** has its own step-by-step guide: [BLOG-GUIDE.md](BLOG-GUIDE.md).

**Placeholder text.** Anything inside `[[double square brackets]]` is placeholder text and shows up highlighted in yellow. When you replace it, remove the brackets too.

---

## 2. Add a new piece of work

1. **Copy the template.** Open the `templates` folder, copy the `new-work` folder, and paste it into the right section folder, for example `src/content/research/`.
2. **Rename the folder.** Use the year first, lower-case letters, and hyphens instead of spaces, for example `2026-grip-strength-study`. Avoid spaces and special characters.
3. **Add your photos.** Put the cover photo in the folder and name it `cover.jpg`, replacing the placeholder. Add any gallery photos as `photo-1.jpg`, `photo-2.jpg` and so on.
4. **Fill in the text.** Open `index.md` in a text editor (see the note below). Fill in each line. The notes starting with `#` explain each field. Delete any optional parts you do not need.
5. **Write the longer description** below the second line of three dashes (`---`).
6. **Preview** (section 3), then **publish** (section 4).

**The fields at a glance**

| Field | Required? | What to write |
| --- | --- | --- |
| `title` | Yes | The title of the work |
| `date` | Yes | Year-month-day, for example `2026-03-14`, or just the year, for example `2024` |
| `type` | Yes | One of the categories for that section, spelled exactly as in `src/sections.yaml` |
| `summary` | Yes | One or two sentences |
| `cover` | Yes | The cover photo file name, for example `./cover.jpg` |
| `coverAlt` | Yes | A short description of the cover photo for people who cannot see it |
| `featured` | No | `true` to show it under "Selected work" on the home page |
| `collaborators` | No | The people and partners involved. They are shown on the page. |
| `collaboratorsLabel` | No | The heading above them, for example `Co-authors` |
| `links` | No | DOI, PDF, slides, news article or any web page |
| `gallery` | No | Extra photos, each with a description |
| `video` | No | A YouTube or Vimeo link, or a short MP4 file in the folder |
| `status` | No | Where the work stands, for example `Ongoing`, `Completed`, `Prototype in development`, `Published`, `In press` or `Under review`. Shown on the card and the page. |
| `citation` | No | For publications: the full reference, with the journal name in `*stars*` for italics. It appears on the page and on the Publications page. |
| `innovation` | No | For a research innovation: `problem` and `users` on the lines below it (indented by two spaces), and optionally `recognition`, `image`, `label` (the small heading shown above the title on the Innovations page, such as `Healthcare`) and `order`. The work is then also listed on the Innovations page. |

| `appearances` | No | For media work: each newspaper, programme or website that published it, with `outlet`, and optionally `date` and `url`. |

**Media contributions.** Newspaper articles, interviews, expert commentary, public talks and other public science communication go in `src/content/community/`, with `type:` set to `Newspaper articles`, `Interviews`, `Expert commentary`, `Public talks` or `Public science communication`. They are then also listed on the Media page. If the same article appeared in several outlets, make one entry and list every outlet under `appearances`, for example:

```
appearances:
  - outlet: theSun
    date: 2026-07-30
    url: https://thesun.my/opinion/silent-health-crisis-hidden-by-the-scales/
  - outlet: Malay Mail
    date: 2026-05-18
    url: https://www.malaymail.com/news/what-you-think/2026/05/18/...
```

**Publications.** Put each publication in `src/content/research/` with `type: Publications`, a `citation`, a `status` and a `links` entry for its DOI labelled `Read the paper`. The Publications page groups them by status: accepted papers appear under "Accepted and in press", and submitted papers under "Under review (not yet accepted)", separate from published work.

**Which program to use for editing.** Any plain text editor works. On Windows, Notepad is fine. A free editor called Visual Studio Code (code.visualstudio.com) is easier because it colours the different parts and shows the folders on the left.

**Text with a colon in it.** If your text contains a colon (`:`), put the whole text inside double quotes, like this:

```
title: "Sarcopenia: a community screening study"
```

---

## 3. Preview the site on your computer

This lets you see your changes before anyone else does. Nothing is published.

1. Open the website folder in **Windows Terminal**. In File Explorer, go into the folder, right-click an empty space and choose **Open in Terminal**. (On Windows 10, click the folder's address bar, type `cmd` and press Enter.)
2. Type this and press Enter:

   ```
   npm run preview
   ```

3. Your web browser opens the site at `http://localhost:4321`. Only your computer can see this address.
4. Leave the Terminal window open. Every time you save a file, the page in your browser updates by itself.
5. When you have finished, go back to Terminal and press **Ctrl** and **C** together to stop the preview.

If you made a mistake in a file, the browser shows a message explaining what to fix and in which file.

---

## 4. Publish your changes

When you are happy with the preview:

1. In Terminal, in the website folder, type:

   ```
   npm run publish
   ```

2. It asks: *In a few words, what did you change?* Type a short note, for example `Added grip strength paper`, and press Enter.
3. The command then:
   - removes location data from your photos and shrinks very large ones
   - checks no file is too large
   - builds the site to check for mistakes
   - saves your changes and sends them to GitHub
4. GitHub rebuilds the live site. It is updated in about **two minutes**.

If anything is wrong, nothing is published and the message tells you what to fix.

To check on progress, open your repository on GitHub and click the **Actions** tab. A green tick means the site is live. A red cross means something went wrong (see section 14).

---

## 5. Change the categories in a section

1. Open `src/sections.yaml`.
2. Each section has a list of categories under `categories:`. Each category is on its own line, starting with a hyphen and a space:

   ```
   research:
     title: Research
     description: Studies of muscle, fat and physical function as people age.
     categories:
       - Publications
       - Current projects
       - Grants
       - Conference presentations
   ```

3. **To add a category,** add a new line in the same style, with the same spacing at the start.
4. **To rename a category,** change it here and also change the `type:` line in every piece of work that uses it. The site will tell you if any piece of work still uses the old name.
5. **To remove a category,** delete its line. First move any work in that category to another one.
6. You can also change each section's one-line `description` here. It appears on the home page panel and at the top of the section page.
7. A section can also have an `overview`, shown at the top of its page: a `heading`, a short `text`, `groups` of points (each with an optional `title` and a list of `items`) and an optional `note`. The research themes are written this way.

Do not change the four section names on the left (`academic:`, `research:`, `community:`, `industry:`) because they match the folder names. You can change the `title:` lines, which are what visitors see.

Filter buttons only appear for categories that have at least one piece of work.

---

## 6. Replace your CV and portrait

The CV lives in `public/documents/` and the portrait in `src/content/about/`.

**CV**
1. Save your CV as a PDF.
2. Name it exactly `Nurdiana_Zainol_Abidin_Academic_CV.pdf`.
3. Put it in `public/documents/`, replacing the old one.
4. In `src/settings.yaml`, change the `cvUpdated:` line to the month, for example `cvUpdated: January 2027`.
5. Publish. The Academic, About and home pages all offer **View** (opens in a new tab) and **Download**, and the file size is shown automatically. The CV is always at `https://drnurdianaabidin.github.io/documents/Nurdiana_Zainol_Abidin_Academic_CV.pdf`, so you can share that link.

Remember that anyone can download your CV. Leave out your home address, phone number, date of birth and identity card number, and the names of anyone who has not agreed to appear (for example co-creators or co-authors you would rather not name).

**Portrait**
1. Choose a photo, ideally upright (portrait shape). It is shown small, about 5 cm wide.
2. Name it `portrait.jpg`.
3. Put it in `src/content/about/`, replacing the old one.
4. In `src/content/about/index.md`, update the `portraitAlt` line, for example `portraitAlt: "Dr Nurdiana Zainol Abidin"`.

**Biography, positions and education** are also in `src/content/about/index.md`. The biography goes below the second `---` line.

---

## 7. Change your details and remove placeholder highlighting

Open `src/settings.yaml`. It contains your name, institution, affiliations, the tagline under your name, the short introduction on the home page, your email, the sentence on the Contact page, your academic profile links (ORCID, Google Scholar and others), and the page title and description used by search engines.

**To list the placeholder text still left**, run this in Terminal:

```
npm run placeholders
```

It lists each file and line that still has text in `[[double square brackets]]`.

**When all the text is real**, turn off the yellow highlighting. In `src/settings.yaml`, change

```
highlightPlaceholders: true
```

to

```
highlightPlaceholders: false
```

and publish.

**What Google reads about you.** The home page and the About page carry a short description of you that visitors do not see but search engines read: your name, post, university and departments, degrees, research areas, portrait and the profile links that have a web address. It is built from `src/settings.yaml` and `src/content/about/index.md`, so it stays up to date when you change those files.

**Visitor counter.** The site can count visits anonymously with [GoatCounter](https://www.goatcounter.com), which is free for personal sites and uses no cookies. Visitors see no counter, only one sentence in the footer saying that visits are counted.

1. Sign up at https://www.goatcounter.com/signup and choose a code, for example `nurdiana`. Your statistics will be at `https://nurdiana.goatcounter.com`.
2. In `src/settings.yaml`, write the code on the `goatcounter:` line, for example `goatcounter: nurdiana`, and publish.
3. Open your GoatCounter address at any time to see visits, the most visited pages, where visitors came from and their countries.

Visits from your own computer while you preview the site are not counted. To stop counting your own visits to the live site, open `https://drnurdianaabidin.github.io/#toggle-goatcounter` once in each browser you use. To turn the counter off, empty the `goatcounter:` line again.

---

## 8. Photos and videos

**Photos**
- JPEG is best. Phone photos are fine.
- iPhones sometimes save photos as HEIC. Change this under **Settings > Camera > Formats > Most Compatible**, or send the photos to your computer as JPEG.
- You do not need to resize photos. The site makes smaller copies in modern formats, in several sizes, so pages load quickly on phones.
- **Location data.** Photos from phones often contain the GPS location where they were taken. The copies shown on the website never include it. `npm run publish` also removes it from your original files before they are uploaded.
- Every photo needs a short description (`coverAlt` or `alt`) for people who use screen readers.
- Only include photos of people who have agreed to appear on the site.

**Videos**
- **Short clips under about 10 MB** (compressed MP4) can go in the work folder. Write the line as `url: ./my-clip.mp4`
- **Anything longer** should go on YouTube (Unlisted is fine) or Vimeo. Paste the address into the `url:` line, for example `url: https://www.youtube.com/watch?v=abc123xyz`
- YouTube and Vimeo videos only load when a visitor presses play, so pages stay fast. YouTube videos use the privacy-enhanced version of YouTube.
- Add a `poster:` photo to choose the still image shown before the video plays. Otherwise the cover photo is used.

---

## 9. Home page figures, timeline, illustrations and research panels

**Headline and title under your name.** In `src/settings.yaml`, `headline:` is the large line on the home page ("Exploring the Science of Healthy Ageing") and `designation:` is your title shown above it. The four phrases under `tagline:` appear as small labels in the home page banner, in the footer and on the Contact page.

**Papers on the home page.** The three papers under "Recent papers" are listed under `homePapers:` in `src/settings.yaml`, by the folder name of each publication in `src/content/research/`, for example `2024-resveratrol-muscle-soreness-review`. Remove the list to show the three newest instead.

**Postgraduate supervision.** The "Postgraduate Research Supervision" section of the Academic page, and the invitation to prospective students below it, are written in `src/supervision.yaml`. Each researcher has a name, programme, research area and, where they apply, the year supervision began, a status, the viva date and outcome, and a `highlight` shown in gold at the top of their card. Add new researchers under `main:` or `co:`, and only list people who are happy to be named. The research interests, the button, the email subject and the list of things to include in an enquiry are under `invitation:`.

**"At a glance" figures.** Also in `src/settings.yaml`, under `highlights:`. Each figure has a `value`, a `label` and an optional `detail`. Write `value: auto` for publications and the site counts them for you. Keep the other numbers up to date by hand, and only include figures you can stand behind.

**Career timeline (About page).** Open `src/timeline.yaml`. Each milestone looks like this:

```
  - year: "2026"
    category: Research
    title: Systematic review in Artificial Intelligence in Medicine
    detail: One or two sentences (optional).
    link: /research/2026-ai-ml-cancer-prediction-models-review/
```

- `category` must be one of Education, Appointments, Research, Leadership or Recognition. Visitors can filter the timeline by these.
- Put a single year in quotation marks, as above. Ranges such as `2012–2015` and the word `Now` do not need them.
- Keep the list newest first.

**Illustrations.** The drawings on the home page, Research, Publications, Media and Innovations pages are original conceptual illustrations, not photographs or research data, and are labelled as such. They live in `src/assets/illustrations/` and are referred to by name: `musculoskeletal`, `bone`, `prediction`, `exercise`, `digital`, `microneedle`, `community`, `physioverse`, `quiz`, `physiotwin`, `semai`, `fibres` and `journal`. Their descriptions for screen readers are in `src/lib/illustrations.ts`. They are generated by `scripts/illustrations.py` (run `python3 scripts/illustrations.py src/assets/illustrations` from the top folder; it needs Python with numpy).

The cover pictures of individual pieces of work are ordinary `cover.jpg` files. Covers that are drawings have a `coverAlt` starting with "Illustration of" or "Abstract graphic of", and the page then labels them as such. When you replace a cover with a real photo, describe the photo in `coverAlt` and the label disappears.

**Research themes and panels.** In `src/sections.yaml`, under `research:`:

- `overview:` holds the five research themes shown as cards. Each group has a `title`, an `intro`, an `image` (one of the illustration names above), a `link` and `linkLabel`, and a list of `items`.
- `features:` holds the large alternating panels further down the Research page. Each has an `id` (used in links such as `/research/#microneedle`), `title`, `kicker` (the small line above the title), `status`, `image`, `text`, an optional `note` and a list of `links`, each with a `label` and `href`. The first three also appear on the home page under "Current research".

**Research innovations page.** A piece of work appears on `/innovations/` when its `index.md` has an `innovation:` block:

```
innovation:
  order: 2
  image: physioverse
  problem: "What problem it addresses."
  users: "Who it is for."
  recognition: "Awards (optional)."
  label: Healthcare
```

`order` sets its position on the page; a number such as `2.5` places an entry between 2 and 3 without renumbering the others. `label` (optional) changes the small heading above the title, which is otherwise the section's name, such as Academic. Use the `status:` line of the same piece of work for its stage, such as `Research prototype` or `Available to students`.

**Motion.** The animated network behind the home page banner has a pause button, stops when it is off screen, and is replaced by a still picture on phones and for visitors who have asked their device to reduce motion. All other movement is a short fade or lift and is switched off for those visitors too.

---

## 10. Making changes on the GitHub website instead

You can make small changes without installing anything, directly on github.com:

1. Go to **https://github.com/drnurdianaabidin/drnurdianaabidin.github.io** and sign in.
2. Click through the folders to the file you want, for example `src/settings.yaml`.
3. Click the **pencil icon** (Edit this file), make your change, then click **Commit changes**.
4. The site rebuilds automatically in about two minutes.

To add photos, open the right folder, then choose **Add file > Upload files**.

**Important:** photos uploaded this way go straight into the public repository with their location data still inside the original file. The website copies are still clean, but the original can be downloaded from GitHub. Before uploading on the GitHub website, remove the data on Windows: right-click the photo, choose **Properties > Details > Remove Properties and Personal Information**, then **Create a copy with all possible properties removed**. Upload the copy.

For adding new pieces of work, using your computer (sections 2 to 4) is easier.

You can also ask Claude to make changes for you, for example: *"Add a new research item about my 2026 grant, here is the text and the photos."*

---

## 11. Setting up your computer (once only)

You only need to do this once, on your Windows computer.

**Step 1. Install three free programs.** Accept the default options in each installer.
- **Git** from https://git-scm.com/download/win
- **Node.js** (choose the version marked **LTS**) from https://nodejs.org
- **GitHub CLI** from https://cli.github.com

**Step 2. Check they installed.** Open **Windows Terminal** (search for "Terminal" in the Start menu) and type each line, pressing Enter after each one. Each should print a version number.

```
git --version
node --version
gh --version
```

If one says "not recognised", close Terminal, open it again and retry. If it still fails, restart the computer.

**Step 3. Sign in to GitHub.**

```
gh auth login
```

Choose **GitHub.com**, then **HTTPS**, then **Yes** to authenticate Git, then **Login with a web browser**. Copy the code shown, press Enter, paste the code in the browser page that opens, and approve.

**Step 4. Tell Git your name** (used to label your changes):

```
git config --global user.name "Nurdiana Zainol Abidin"
git config --global user.email "your-email@example.com"
```

Use the email address of your GitHub account.

**Step 5. Download the website to your computer.** This creates a folder in your Documents:

```
cd Documents
gh repo clone drnurdianaabidin/drnurdianaabidin.github.io
cd drnurdianaabidin.github.io
npm install
```

`npm install` takes a minute or two. From now on, the website lives in `Documents\drnurdianaabidin.github.io`.

**Step 6. Try it.** Type `npm run preview`. Your browser should open the site.

**Working on more than one computer, or after editing on github.com?** Before you start making changes, open Terminal in the website folder and type `git pull` to fetch the latest version.

---

## 12. Using your own domain later

You can connect your own address, such as nurdiana.com, at any time. Nothing needs to be rebuilt.

1. **Buy the domain** from a registrar such as Namecheap, Cloudflare or Exabytes (about RM 50 to RM 100 a year for a .com).
2. **Point it at GitHub.** In the registrar's DNS settings, add these records:

   | Type | Name | Value |
   | --- | --- | --- |
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | drnurdianaabidin.github.io |

3. **Tell GitHub.** In your repository on github.com, go to **Settings > Pages > Custom domain**, type the domain, and click **Save**. Wait for the check to pass (it can take up to a day), then tick **Enforce HTTPS**.
4. **Tell the website.** In `src/settings.yaml`, change `siteUrl` to the new address, for example `siteUrl: https://nurdiana.com`, and publish. This keeps search engines and shared links pointing to the right place.

The old github.io address will forward to the new one automatically.

---

## 13. Limits and privacy

**GitHub Pages limits** (all free):
- The published site must stay under **1 GB**.
- No single file can be over **100 MB**.
- Visitors can download about **100 GB a month** in total, which is plenty for a site like this, but not for long videos. This is why longer videos go on YouTube or Vimeo.

`npm run publish` warns you before you reach any of these limits.

**Everything in the repository is public.** Anyone can see every file in it, including old versions. Never put any of these in it:
- unpublished data or results
- drafts you are not ready to share
- student records, marks or personal details
- ethics documents, contracts or other private files
- photos of people who have not agreed

If something private is ever uploaded by mistake, deleting it is not enough because old versions stay visible. Ask for help to remove it from the history.

---

## 14. If something goes wrong

**The preview or publish shows an error.** Read the message. It names the file and says what is missing or misspelled. Common causes:
- a required line is missing, such as `coverAlt:`
- the `type:` does not exactly match a category in `src/sections.yaml`
- a photo file name in `index.md` does not match the actual file name (check capital letters and `.jpg` against `.jpeg`)
- text containing a colon is not inside double quotes
- the spaces at the start of a line do not line up with the lines around it

**The Actions tab on GitHub shows a red cross.** Click on it to see the message. The live site keeps showing the last working version until the problem is fixed, so visitors never see a broken site.

**You want to undo a change.** On GitHub, the **History** button on any file shows earlier versions, and you can copy back the old text.

**Still stuck?** Ask Claude, and paste the error message.
