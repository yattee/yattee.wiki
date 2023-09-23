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
App supports custom URL scheme which you can use for integrations:

`yattee://watch?v=dQw4w9WgXcQ`

### Shortcuts 
You can use Shortcuts to open video links in Yattee using Share Sheet:

[Download Shortcut 1](https://www.icloud.com/shortcuts/ee2d8fc87f5f4d78804b582cd778d851) (credits: [sirnacnud](https://github.com/sirnacnud))

[Download Shortcut 2](https://www.icloud.com/shortcuts/dfa0ce2c7508497e9bd1b9569ec73f66) (credits: [gitg33k](https://github.com/gitg33k))
