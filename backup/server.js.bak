import express from 'express';
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

const app = express();
const PORT = Number(process.env.PORT) || 3000;
const HOST = '0.0.0.0';
const indexFile = path.join(__dirname, 'index.html');

app.disable('x-powered-by');

app.get('/', (_req, res) => {
  res.sendFile(indexFile);
});

app.get('/index.html', (_req, res) => {
  res.sendFile(indexFile);
});

app.use((_req, res) => {
  res.sendFile(indexFile);
});

app.listen(PORT, HOST, () => {
  console.log(`Server listening on http://${HOST}:${PORT}`);
});
