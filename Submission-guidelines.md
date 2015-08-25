# Submission guidelines
The Young Mercy Links site uses a system called [Jekyll](http://jekyllrb.com) to process each page. As a result of this, we're able to [host it online for free](https://pages.github.com). Unfortunately, this also means there is no way of editing posts online, for people who aren't familiar with git to publish content, or for [WYSIWYG editing](https://en.wikipedia.org/wiki/WYSIWYG).

To publish content on the site, you will need to send the content you want published to one of the site managers and ask them to upload it. Use these guidelines to format the content you want uploaded.

## Updates to pages
If you want the content on a page updated, corrected or deleted, send one of the site managers a message telling them exactly which page you want altered, and include a link to the page. Send them a clearly named file with the new content you want uploaded in [[Markdown|Markdown]] format, and if you want multiple changes make sure you tell them in the message exactly which files are relevant to which pages.

## New pages
If you want to make a new page, there are three types you can make:
- [[Event pages|Submission guidelines#event-pages]]
- [[Info pages|Submission guidelines#info-pages]]
- [[Blog posts|Submission guidelines#blog-posts]]

Create a file written in [[Markdown|Markdown]] with the correct front matter, and [[named correctly|Submission guidelines#filenames]], then send it to a site manager. Make sure you tell them if you want any [[shortlinks|Submission guidelines#shortlinks]] or have any requests for the [[permalink|Submission guidelines#permalinks]], and don't forget to include any images you want.

### Event pages
These pages will appear in the list on the ['Events' page](http://yml.org.au/events.html) (accessible from the navigation bar) and under certain circumstances, on the [home page](http://yml.org.au). Use this type of page if you want to announce or provide information, directions, speakers, etc. for an event, especially *before* the event has occurred. If there is no corresponding info page, then event pages can have a shortink if necessary.

### Info pages
These pages aren't accessible from within the site navigation, but they can be linked to from within an event page, or a blog post. Use these to provide further information from an evening, like links to other organisations or follow-ups from the event. These are particularly useful *after* an event has occurred. These pages can also have a shortlink.

### Blog posts
Blog posts are for updates and articles, e.g.: announcing a future event that hasn't be developed yet, or reflecting on an event that's occurred, or to discuss events or programs that aren't hosted by YML. Blog posts are available on the ['Blog' page](http://yml.org.au/blog.html) and can be subscribed to by RSS, so they can't be altered after they're published, and they should be current. Blog posts can't have shortlinks, and shouldn't be used as a resource for people to get important information about events.

## Front matter
All files on the site that will be processed by Jekyll into a page have to have front matter. This is a section at the very start of the file between triple hyphens. Make sure you include this in any full-page files. Each type of page needs different values in the front matter, copy-and-paste the relevant front matter for your page below, then replace the values with the correct ones.

### Event pages
```
—
layout: events
title: "Title of event"
shorttitle: simplified-title
start: YYYY-MM-DD hh:mm:ss
end: YYYY-MM-DD hh:mm:ss
times: 0pm to 0pm
location: "Location"
gm-link: "Link to the location on Google Maps"
excerpt: >
  Short description of the event.
—
```

### Info pages
```
—
layout: page
title: "We'll walk with you"
—
```

### Blog post
```
—
layout: post
title: 'Title of the blog post'
date: YYYY-MM-DD hh:mm
tags: ['the list', 'of', 'all', 'the tags']
author: Author's name
—
```

## Filenames
Use descriptive filenames for each file you send. If the files you're sending are going to be a self-contained page, label them like so:
- Event pages: `YYYY-MM-DD-name-of-event.markdown`
- Info pages: `YYYY-MM-DD-name-of-event-info.markdown` or `YYYY-short-descriptive-name.markdown`
- Blog posts: `YYYY-MM-DD-title-of-blog-post.markdown`

Blog posts especially **must** be named this way, and any blog posts that aren't will be rejected.

## Permalinks
Each page uploaded to the site will have a permalink. This is the full link that you can use to share the page on Facebook. It will look like `http://yml.org.au/links/events/2015/walk-with-you.html`, depending on what kind of page it is.

### Shortlinks
Some pages can also have a shortlink, like `yml.org.au/walk15`, as well as their normal permalink. This is useful if you need to have a short link that's easy to type or remember, for example on a banner, or in a leaflet handed out at an event. Some shortlinks won't be available, and it's at the discretion of a site manager which shortlinks you can use. If you want to use a shortlink, especially if it's related to an event, choose one that:
1. is unique, and unlikely to be used again in future
2. incorporates the year, to reduce the chance of it being needed again.

For special pages which won't change over time and act as a central hub or resource, very memorable shortlinks (like `yml.org.au/join` or `yml.org.au/homeless`) can be used—discuss these sorts of projects with a site administrator and the YML coordinator.