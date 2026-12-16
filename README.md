# eugeniocarocci.com

Source of my personal website, [eugeniocarocci.com](https://eugeniocarocci.com): profile, career history, project case 
studies and writing.

## Stack

A single static `index.html` with no build step. Styling uses Tailwind CSS from its CDN, and the case studies are sourced 
from my [brag document](https://github.com/eugcar/brag-document).

## Deployment

The site is deployed through **Cloudflare Workers & Pages**.

## Local Preview

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```
