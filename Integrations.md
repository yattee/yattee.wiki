### macOS
With [Finicky](https://github.com/johnste/finicky) you can configure your system to open all the video links in the app. Example configuration:
```js
{
  match: [
    finicky.matchDomains(/(.*\.)?youtube.com/),
    finicky.matchDomains(/(.*\.)?youtu.be/)
  ],
  browser: "/Applications/Yattee.app"
}
```
### macOS/iOS
App supports custom URL scheme, you can use it like this:

<a href="yattee://watch?v=dQw4w9WgXcQ">yattee://watch?v=dQw4w9WgXcQ</a>