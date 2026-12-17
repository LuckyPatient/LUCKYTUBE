# LUCKYTUBE
BEST ONE ON THR EARTH

// Run: node server.js   (keys come from environment variables, never from the browser)
const http = require('http');
const fs = require('fs');
const path = require('path');

const PORT = process.env.PORT || 8080;
const KEYS = {
  youtube: process.env.YOUTUBE_API_KEY,
  newsapi: process.env.NEWS_API_KEY,
  gemini: process.env.GEMINI_API_KEY,
  football: process.env.FOOTBALL_API_KEY
};
const GEMINI_MODEL = process.env.GEMINI_MODEL || 'gemini-1.5-flash';
const NEWS_COUNTRY = process.env.NEWS_COUNTRY || 'us';
// 'newsdata' for Newsdata.io keys (pub_...), 'newsapi' for NewsAPI.org keys
const NEWS_PROVIDER = process.env.NEWS_PROVIDER || 'newsdata';
const NEWSDATA_CAT = { general: 'top', business: 'business', entertainment: 'entertainment', health: 'health', science: 'science', sports: 'sports', technology: 'technology' };
// Turn Newsdata.io results into the article shape the site already uses.
const toArticles = (items) => ({ status: 'ok', articles: (items || []).map(a => ({
  title: a.title || '', description: a.description || '', url: a.link || '', urlToImage: a.image_url || '',
  publishedAt: a.pubDate ? new Date(a.pubDate.replace(' ', 'T') + 'Z').toISOString() : '',
  source: { name: a.source_id || (Array.isArray(a.creator) ? a.creator[0] : '') || '' }
})) });
async function newsdata(key, params) {
  const u = new URL('https://newsdata.io/api/1/latest');
  u.searchParams.set('apikey', key);
  u.searchParams.set('language', 'en');
  Object.entries(params).forEach(([k, v]) => { if (v) u.searchParams.set(k, v); });
  const d = await upstream(u, {}, 5 * 60e3);
  return toArticles(d.results);
}
const COMPETITIONS = ['PL', 'PD', 'SA', 'BL1', 'FL1', 'CL'];
const NEWS_CATS = ['general', 'business', 'technology', 'sports', 'health', 'science', 'entertainment'];
const DIST = path.join(__dirname, 'dist');
const cache = new Map();

const CORS = { 'Access-Control-Allow-Origin': process.env.ALLOW_ORIGIN || '*', 'Access-Control-Allow-Headers': 'Content-Type', 'Access-Control-Allow-Methods': 'GET,POST,OPTIONS' };
const send = (res, code, obj) => { res.writeHead(code, { ...CORS, 'Content-Type': 'application/json; charset=utf-8', 'Cache-Control': 'no-store' }); res.end(JSON.stringify(obj)); };
const clean = (v, max = 100) => String(v ?? '').replace(/[<>]/g, '').trim().slice(0, max);
const num = (v, d, min, max) => Math.min(max, Math.max(min, parseInt(v, 10) || d));
async function upstream(url, headers = {}, ttlMs = 0) {
  url = String(url);
  const hit = cache.get(url);
  if (hit && hit.exp > Date.now()) return hit.data;
  const r = await fetch(url, { headers });
  if (!r.ok) throw new Error(`Upstream service returned ${r.status}`);
  const data = await r.json();
  if (ttlMs) cache.set(url, { data, exp: Date.now() + ttlMs });
  return data;
}
const need = (name) => { if (!KEYS[name]) { const e = new Error(`${name} key is not set on the server`); e.status = 503; throw e; } return KEYS[name]; };

const routes = {
  '/api/health': async () => ({ youtube: !!KEYS.youtube, newsapi: !!KEYS.newsapi, gemini: !!KEYS.gemini, football: !!KEYS.football, gamemonetize: true }),

  '/api/youtube/search': async (q) => {
    const key = need('youtube');
    const u = new URL('https://www.googleapis.com/youtube/v3/search');
    Object.entries({ part: 'snippet', type: 'video', videoEmbeddable: 'true', safeSearch: 'moderate', maxResults: num(q.max, 24, 1, 50), q: clean(q.q) || 'popular', key })
      .forEach(([k, v]) => u.searchParams.set(k, v));
    if (q.categoryId) u.searchParams.set('videoCategoryId', clean(q.categoryId, 3));
    return { items: (await upstream(u)).items.map(ytMap) };
  },
  '/api/youtube/shorts': async (q) => {
    const key = need('youtube');
    const u = new URL('https://www.googleapis.com/youtube/v3/search');
    Object.entries({ part: 'snippet', type: 'video', videoDuration: 'short', videoEmbeddable: 'true', safeSearch: 'moderate', maxResults: num(q.max, 20, 1, 50), q: clean(q.q) || 'shorts', key })
      .forEach(([k, v]) => u.searchParams.set(k, v));
    return { items: (await upstream(u)).items.map(ytMap) };
  },
  '/api/youtube/popular': async (q) => {
    const key = need('youtube');
    const u = new URL('https://www.googleapis.com/youtube/v3/videos');
    Object.entries({ part: 'snippet', chart: 'mostPopular', regionCode: 'US', maxResults: num(q.max, 24, 1, 50), key }).forEach(([k, v]) => u.searchParams.set(k, v));
    return { items: (await upstream(u, {}, 10 * 60e3)).items.map(ytMap) };
  },

  '/api/news/top': async (q) => {
    const key = need('newsapi');
    const cat = NEWS_CATS.includes(q.category) ? q.category : 'general';
    if (NEWS_PROVIDER === 'newsdata') return newsdata(key, { category: NEWSDATA_CAT[cat] === 'top' ? '' : NEWSDATA_CAT[cat] });
    const u = new URL('https://newsapi.org/v2/top-headlines');
    Object.entries({ country: NEWS_COUNTRY, category: cat, pageSize: num(q.pageSize, 20, 1, 50) }).forEach(([k, v]) => u.searchParams.set(k, v));
    return upstream(u, { 'X-Api-Key': key }, 5 * 60e3);
  },
  '/api/news/search': async (q) => {
    const key = need('newsapi');
    if (NEWS_PROVIDER === 'newsdata') return newsdata(key, { q: clean(q.q) || 'news' });
    const u = new URL('https://newsapi.org/v2/everything');
    Object.entries({ q: clean(q.q) || 'news', language: 'en', sortBy: 'publishedAt', pageSize: num(q.pageSize, 20, 1, 50) }).forEach(([k, v]) => u.searchParams.set(k, v));
    return upstream(u, { 'X-Api-Key': key }, 5 * 60e3);
  },

  '/api/games': async (q) => {
    const page = num(q.page, 1, 1, 50);
    return upstream(`https://gamemonetize.com/feed.php?format=0&page=${page}`, {}, 30 * 60e3);
  },

  '/api/football/matches': async (q) => {
    const key = need('football'), c = COMPETITIONS.includes(q.competition) ? q.competition : 'PL';
    const status = q.status === 'FINISHED' ? 'FINISHED' : 'SCHEDULED';
    return upstream(`https://api.football-data.org/v4/competitions/${c}/matches?status=${status}`, { 'X-Auth-Token': key }, 10 * 60e3);
  },
  '/api/football/standings': async (q) => {
    const key = need('football'), c = COMPETITIONS.includes(q.competition) ? q.competition : 'PL';
    return upstream(`https://api.football-data.org/v4/competitions/${c}/standings`, { 'X-Auth-Token': key }, 10 * 60e3);
  },
  '/api/football/teams': async (q) => {
    const key = need('football'), c = COMPETITIONS.includes(q.competition) ? q.competition : 'PL';
    return upstream(`https://api.football-data.org/v4/competitions/${c}/teams`, { 'X-Auth-Token': key }, 60 * 60e3);
  }
};

async function geminiChat(body) {
  const key = need('gemini');
  const msgs = Array.isArray(body.messages) ? body.messages.slice(-12) : [];
  if (!msgs.length) { const e = new Error('Send a message first.'); e.status = 400; throw e; }
  const contents = msgs.map((m) => {
    const parts = [{ text: clean(m.text, 4000) }];
    return { role: m.role === 'model' ? 'model' : 'user', parts };
  });
  const last = contents[contents.length - 1];
  if (body.document && typeof body.document.text === 'string') {
    last.parts.unshift({ text: `Document "${clean(body.document.name, 80)}":\n${body.document.text.slice(0, 200000)}` });
  }
  if (body.image && /^image\/(png|jpeg|webp|gif)$/.test(body.image.mimeType) && typeof body.image.data === 'string' && body.image.data.length < 6e6) {
    last.parts.push({ inline_data: { mime_type: body.image.mimeType, data: body.image.data } });
  }
  const r = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/${GEMINI_MODEL}:generateContent`, {
    method: 'POST', headers: { 'Content-Type': 'application/json', 'x-goog-api-key': key },
    body: JSON.stringify({ contents, generationConfig: { temperature: 0.7, maxOutputTokens: 1024 } })
  });
  if (!r.ok) throw new Error(`Gemini returned ${r.status}. Check the API key and quota.`);
  const j = await r.json();
  return { text: j.candidates?.[0]?.content?.parts?.map(p => p.text || '').join('') || '' };
}

const ytMap = (i) => ({
  id: i.id?.videoId || i.id,
  title: i.snippet?.title || '',
  channel: i.snippet?.channelTitle || '',
  publishedAt: i.snippet?.publishedAt || '',
  thumb: i.snippet?.thumbnails?.high?.url || i.snippet?.thumbnails?.medium?.url || ''
});

const MIME = { '.html': 'text/html', '.js': 'application/javascript', '.css': 'text/css', '.png': 'image/png', '.svg': 'image/svg+xml', '.jpg': 'image/jpeg' };
http.createServer(async (req, res) => {
  try {
    const url = new URL(req.url, 'http://x');
    if (req.method === 'OPTIONS') { res.writeHead(204, CORS); return res.end(); }
    if (url.pathname.startsWith('/api/')) {
      if (url.pathname === '/api/gemini/chat' && req.method === 'POST') {
        let raw = ''; for await (const c of req) { raw += c; if (raw.length > 8e6) throw Object.assign(new Error('Request too large'), { status: 413 }); }
        return send(res, 200, await geminiChat(JSON.parse(raw || '{}')));
      }
      const fn = routes[url.pathname];
      if (!fn) return send(res, 404, { error: 'Unknown API route' });
      const query = Object.fromEntries(url.searchParams);
      return send(res, 200, await fn(query));
    }
    const file = path.join(DIST, url.pathname === '/' ? 'index.html' : path.normalize(url.pathname));
    if (!file.startsWith(DIST)) return send(res, 403, { error: 'Forbidden' });
    fs.readFile(file, (err, data) => {
      if (err) return send(res, 404, { error: 'Not found' });
      res.writeHead(200, { 'Content-Type': MIME[path.extname(file)] || 'application/octet-stream' });
      res.end(data);
    });
  } catch (e) {
    console.error(e.message);
    send(res, e.status || 502, { error: e.status ? e.message : 'The service is unavailable right now. Please try again.' });
  }
}).listen(PORT, () => console.log(`LUCKY TUBE running on http://localhost:${PORT}`));
