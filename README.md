# ryan-lam.github.io

This repo contains the code for my personal website, [ryanlam.ca](https://ryanlam.ca/). 

It is built using a static site generator ([Hexo.io](https://hexo.io/)) and the static code is found in the `/docs` folder

## Build

```
npm install
npm run clean && npm run build
```

`npm run clean` deletes the whole `/docs` folder, so anything that must survive a rebuild has to live in `/source`. The custom domain file (`CNAME`) is kept at `source/CNAME` for this reason.
