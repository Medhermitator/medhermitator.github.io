# How to write a blog post

You don't need to install anything. You write and edit posts in your web browser, and the site updates by itself a minute or two after you save.

## The easy way: the blog editor

**One-time setup (about 3 minutes):**

1. Go to https://app.pagescms.org and click **Sign in with GitHub**.
2. When asked, install the Pages CMS app on your GitHub account and give it access to the `medhermitator.github.io` repository.
3. Pick that repository. You will see **Blog posts** in the left menu.

**Writing a post:**

1. Go to `https://medhermitator.github.io/admin/` (bookmark it) and click **Sign in with GitHub to write a post**. You can also go straight to https://app.pagescms.org.
2. Click **Blog posts**, then **Add an entry**.
3. Type a title, check the date, add tags if you like, and write your post in the editor. It works like a word processor: bold, headings, lists, links and pictures are on the toolbar.
4. Click **Save**. The post is live a minute or two later.

**Editing or deleting a post:** open **Blog posts**, click the post, change it and **Save**, or use the menu to delete it.

**Drafts:** switch **Published** off before saving, and the post stays hidden until you switch it back on.

**Pictures:** use the picture button in the editor. Uploaded pictures are stored in `images/blog`.


**Who can post?** Only you. Your website is public, but it is only a set of files that GitHub serves. Posts can be saved only by a GitHub account that has write access to your site's repository, and that is only your account. If a visitor finds `/admin/`, it only links to the editor. They can sign in there with their own GitHub account, but they can only see their own repositories, never yours. The `/admin/` page is not in the menu and asks search engines not to list it, so bookmark it.

To keep it that way:
- Turn on two-factor authentication for your GitHub account (GitHub: Settings > Password and authentication).
- Don't add other people as collaborators on the repository unless you want them to be able to post.

## The other way: directly on github.com

Use this if the editor is ever unavailable.

### Writing a post on github.com

1. Sign in to github.com.
2. Click this link: **[Write a new post](https://github.com/medhermitator/medhermitator.github.io/new/master?filename=_posts/2027-01-01-my-title.md&value=---%0Atitle%3A%20%22Write%20your%20title%20here%22%0Adate%3A%202027-01-01%0Atags%3A%20%5Bthoughts%5D%0A---%0A%0AWrite%20your%20first%20paragraph%20here.%20It%20is%20shown%20as%20the%20preview%20on%20the%20Blog%20page.%0A%0A%3C%21--more--%3E%0A%0AWrite%20the%20rest%20of%20your%20post%20here.%20Leave%20an%20empty%20line%20between%20paragraphs.%0A%0A%23%23%20A%20heading%2C%20if%20you%20want%20one%0A%0A-%20A%20bullet%20point%0A-%20Another%20bullet%20point%0A%0A%21%5BDescribe%20the%20picture%5D%28/images/blog/your-picture.png%29%0A)**
   It opens a new file that already has the post template filled in.
3. At the top, change the file name `2027-01-01-my-title.md` to today's date and a few words of your title, using dashes instead of spaces. Example: `2027-03-14-thoughts-on-pi-day.md`
4. In the template, change the `title` and `date` lines and write your post below the second `---` line. Keep the lines between the two `---` marks; they tell the site the title and date.
5. Scroll down and click **Commit changes**.

Your post appears at the top of the Blog page and in the latest posts on the Home page. Its address looks like `https://medhermitator.github.io/blog/2027/03/14/thoughts-on-pi-day/`.

If the link doesn't open, go to the repository, open the `_posts` folder, click **Add file > Create new file**, and paste in the template from `_templates/new-post.md`.

## The template

    ---
    title: "Write your title here"
    date: 2027-01-01
    tags: [thoughts]
    ---

    Write your first paragraph here. It is shown as the preview on the Blog page.

    <!--more-->

    Write the rest of your post here.

- **title**: keep the quote marks around it.
- **date**: year-month-day, same as in the file name.
- **tags**: optional words in square brackets, separated by commas, like `[travel, books]`. Delete the line if you don't want tags.
- **`<!--more-->`**: everything above it is the preview on the Blog page. You can delete it, and the first paragraph becomes the preview.

## Formatting cheat sheet

| You type | You get |
|---|---|
| `**bold**` | **bold** |
| `*italic*` | *italic* |
| `## Heading` | a section heading |
| `- item` | a bullet point |
| `1. item` | a numbered list |
| `[words](https://example.com)` | a link |
| `> quote` | an indented quote |
| an empty line | a new paragraph |

For code, put three backticks (```) on a line before and after it.

## Adding a picture

1. Open the `images/blog` folder on github.com, click **Add file > Upload files**, drop in your picture and commit.
2. In your post, write `![short description](/images/blog/your-picture.jpg)` using the picture's exact file name.

## Editing or deleting a post

Open the post in the `_posts` folder on github.com. The pencil icon edits it; the **...** menu has **Delete file**.

## Saving a draft without publishing

Add a line `published: false` between the two `---` marks. The post stays hidden until you remove that line.

## If a post doesn't show up

- The file must be in `_posts` and its name must start with a date like `2027-03-14-` and end in `.md`.
- A date in the future is hidden until that day.
- Check the **Actions** tab in the repository: a red X means the build failed, usually from a missing `---` line or a missing quote mark in the title.

## Preview on your own computer (optional, for later)

With Ruby installed, run `bundle install` and then `bundle exec jekyll serve` in the site folder, and open http://localhost:4000/blog/.
