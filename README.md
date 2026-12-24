# www.reallycare.org

The sales website for Plait, built with [Astro](https://astro.build) as a static site and served by a small Node server.

## Working on the site

```sh
npm install
npm run dev        # http://localhost:4321, reloads as you edit
```

- Pages live in `src/pages/`. Blog posts are Markdown files in `src/content/blog/`.
- Feature descriptions are in `src/data/features.ts`. The homepage and the Plait page both use them.
- Price settings (15p rate, £75 minimum) are in `src/components/PriceCalculator.astro`.
- Colours, fonts and light/dark mode are set in `src/styles/global.css`.

### Adding a blog post

Create `src/content/blog/My-Post-Title.md`:

```md
---
slug: My-Post-Title
title: My post title
date: 2026-11-01 10:00:00
description: One sentence for search results and the blog index.
tags: [News]
categories: [Announcement]
---
Post text in Markdown…
```

It will appear at `/2026/11/01/My-Post-Title/`.

## Running in production

```sh
npm ci
npm run build      # writes the site to dist/
npm start          # serves dist/ on port 3003
```

`server/server.mjs`:

- serves `dist/` from memory, with brotli/gzip compression
- sets the security headers, including a Content Security Policy that hashes the site's inline scripts automatically at startup
- redirects old Hexo URLs (`/solutions/`, `/tags/...`, `/privacy.html` for the mobile app, and so on)
- handles the demo form (`POST /api/demo`) by emailing the request, via Amazon SES, to the Plait support inbox

Restart the server after every build, because it loads `dist/` at startup.

### Keeping bots off the demo form

There is no visible captcha. Requests are refused unless the browser has run the page's script, which does a small calculation when the button is pressed (`checkPassed` in `server/server.mjs`). There is also a hidden field that only bots fill in, and a limit of 5 requests an hour from one IP address on each server. `demo-refused` events in the logs give the reason.

### Environment variables

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `3003` | Port to listen on (TLS is handled by the proxy in front) |
| `DEMO_TO` | `support@reallycare.plaitapp.org` | Where demo requests are sent |
| `DEMO_FROM` | `noreply@reallycare.plaitapp.org` | Sender, on an SES-verified domain |
| `AWS_REGION` | `eu-west-2` | SES region |
| `DEMO_DRY_RUN` | unset | If set, demo requests are logged instead of emailed, and nothing is sent to CloudWatch |
| `LOG_GROUP` | `/reallycare-org/website` | CloudWatch Logs group |

AWS credentials are found through the AWS SDK's standard chain (environment variables, `~/.aws/credentials` or an instance role). They need permission to call `ses:SendEmail` (or `ses:SendRawEmail`).

They also need `logs:CreateLogStream` and `logs:PutLogEvents` on the log group.

### Logs

The web servers are replaced every couple of hours, so their local logs don't last. Server starts and the outcome of each demo request are also sent to CloudWatch Logs. Visitors' details are left out. The events are `server-started`, `demo-sent`, `demo-refused` and `demo-failed` (with the error).

To see the last 30 days:

```sh
aws logs tail /reallycare-org/website --since 30d --region eu-west-2
```

The log group was set up once, keeping entries for 180 days, with:

```sh
aws logs create-log-group --log-group-name /reallycare-org/website --region eu-west-2
aws logs put-retention-policy --log-group-name /reallycare-org/website --retention-in-days 180 --region eu-west-2
```

### Testing the production build locally

```sh
npm run build && DEMO_DRY_RUN=1 PORT=3013 npm start
```
