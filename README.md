# Reddit Lookup

A mobile-first static web app for ordinary public Reddit author searches and publicly indexed PullPush archive results. No backend, framework, API key, or build step.

## Use

Open the GitHub Pages site in Safari, enter a Reddit username, and select Posts or Comments to open Reddit's own search sorted newest first. The archive panel requests up to 50 submissions and 50 comments from PullPush, and offers a summary, date range, subreddit filters, and links to the original Reddit pages.

On iPhone: Safari → Share → Add to Home Screen.

## Hosting

GitHub Pages publishes the main branch root. All HTML, styles, and application logic are contained in `index.html`. The manifest and PNG supply home-screen metadata.

## Limitations and data

PullPush is an independent public index. Availability, CORS, coverage, rate limits, and archive freshness are outside this project's control. Results are not a complete account history; an empty response does not mean no activity. Deletion/removal markers describe the archive record, not the current Reddit page. The app neither reconstructs absent content nor queries non-public Reddit sources. Usernames are sent to the selected services when searching, and recent usernames are saved locally on the device.

## Code structure

The `RedditLookup` module implements normalization, URL construction, archive fetching and response normalization, summaries, and local storage. The UI functions render the current state and manage interactions. No credentials or user data are embedded in the source.

## References

- [Reddit search](https://www.reddit.com/search/)
- [PullPush](https://pullpush.io/)
- [Ghostddit reference](https://github.com/ghostddit/ghostddit-extension)
