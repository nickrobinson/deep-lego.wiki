Pull list of images from github:

```
curl "https://api.github.com/repos/nickrobinson/deep-lego/contents/dataset/minifigure?ref=master" | jq '.[] | .download_url' | sed 's/\"//g'
```