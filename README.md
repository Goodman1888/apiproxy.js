export const config = { runtime: 'edge' }; // 使用边缘运行时，速度最快
export default async (req) => {
  const url = new URL(req.url);
  // 将请求目标替换为 Google 官方 API 域名
  const targetUrl = 'https://generativelanguage.googleapis.com' + url.pathname + url.search;
  
  const modifiedRequest = new Request(targetUrl, {
    method: req.method,
    headers: req.headers,
    body: req.body,
    duplex: 'half'
  });

  return fetch(modifiedRequest); // 转发请求并返回结果
};
