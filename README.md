# Docker Dev — Node + Docker example

A minimal Node project with a Dockerfile in `src`.

**Project**
- Simple Node server: [server.js](server.js)
- Dockerfile: [src/dockerfile](src/dockerfile)
- Node manifest: [src/package.json](src/package.json)

**Prerequisites**
- Node.js (v16+ recommended)
- Docker (for containerized runs)

**Quick start — Docker**
Build the image (Dockerfile is in `src`):

```bash
docker build -f src/dockerfile -t docker-dev:latest .
```

Run the container:

```bash
docker run -p 3000:3000 --rm docker-dev:latest
```

Adjust the port mapping if your `server.js` listens on a different port.

**Quick start — Local (non-Docker)**
If you prefer running locally, install dependencies from the `src` folder and start the server from the project root:

```bash
cd src
npm install
cd ..
node server.js
```

Note: `package.json` is located in `src`; if you prefer, move it to the project root or run the server from `src` and adjust paths accordingly.

**Project structure**
- `server.js` — application entry point (project root)
- `src/dockerfile` — Dockerfile used to create the image
- `src/package.json` — Node dependencies and scripts

**Next steps**
- Verify the server runs locally and in Docker
- Add a `.dockerignore` and improve Dockerfile as needed

License: MIT (add your preferred license file)
