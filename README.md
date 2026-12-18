# bili-parse-api
api.xingzhige.com快停了，于是复刻了个相似功能的B站解析API

## 平台

- PHP

- Cloudflare Workers

## 部署

### PHP方式

直接部署

Apache一般DirectoryIndex即可

Nginx加一条

`
location /API/b_parse/ {
    try_files $uri $uri/ /API/b_parse/index.php?$query_string;
}
`

如果被B站封控，填上Cookies大概率能解决

### Cloudflare Workers

⚠️Cloudflare的出口IP可能会被判定**高风险**，增加412概率

复制index.js粘贴到Workers即可

或

`
cd /workspace/bili-parse-api/worker
npx wrangler deploy
`

可选，但建议：降低 412 概率

`
npx wrangler secret put BILI_COOKIE
`

# 使用以下来测试
`
curl 'https://your_domain/?url=Shared_URL'
`