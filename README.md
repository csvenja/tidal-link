# tidal-link

Tidal 清单链接的 https 中转页。Claude app 里点不开 `tidal://` 链接，推送里改放
`https://csvenja.github.io/tidal-link/#d=<base64url>`，这个页面把它转成
`tidal://add?d=<base64url>` 再交给 Tidal。

`#` 后面的内容只在浏览器里读，不会发给服务器。格式见 Tidal 设计文档 §8.6。
