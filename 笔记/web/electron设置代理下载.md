---
title: electron设置代理下载
tags: [electron, npm, 代理]
created: 2024-01-15
---

# electron设置代理下载

```shell
npx cross-env ELECTRON_GET_USE_PROXY=true GLOBAL_AGENT_HTTPS_PROXY=http://localhost:3128 npm install electron -D
```

把`GLOBAL_AGENT_HTTPS_PROXY`替换成自己的代理即可下载安装,
参考[链接](https://stackoverflow.com/questions/60054531/how-can-i-solve-the-connection-problem-during-npm-install-behind-a-proxy)
