# test-project

A Node.js project that loads environment variables with [dotenv](https://github.com/motdotla/dotenv).

Repository: [github.com/spacebd085/test-project](https://github.com/spacebd085/test-project)

## Requirements

- Node.js 18 or later
- npm

## Setup

```bash
git clone https://github.com/spacebd085/test-project.git
cd test-project
npm install
```

Create a `.env` file in the project root for local configuration. Do not commit that file.

```env
EXAMPLE_KEY=value
```

Load it from application code:

```js
require("dotenv").config();

console.log(process.env.EXAMPLE_KEY);
```

## Scripts

| Command | What it does |
| --- | --- |
| `npm test` | Placeholder. No tests are defined yet. |

## Project layout

| Path | Purpose |
| --- | --- |
| `package.json` | Project metadata and dependencies |
| `cursor.md` | Notes on the intended stack |

`package.json` lists `index.js` as the entry point. That file is not in the repo yet.

## License

ISC
