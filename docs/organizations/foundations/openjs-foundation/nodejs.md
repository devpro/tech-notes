# Node.js

> Node.js is a free, open-source, cross-platform JavaScript runtime environment that lets developers create servers, web apps, command line tools and scripts.

🌐 [nodejs.org](https://nodejs.org/)

## Installation

📖 [nodejs.org](https://nodejs.org/en/download)

### Linux

Install with NVM:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.4/install.sh | bash
\. "$HOME/.nvm/nvm.sh"
nvm install 24
nvm ls
node -v
npm -v
```

Update with:

```bash
nvm install 24
nvm alias default 24
nvm use 24
```

### Windows

[Install Node.js on Windows](https://learn.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-windows)

[nvm-windows/nvm](https://github.com/nvm-windows/nvm)

```dos
winget install nvm-windows
nvm install lts
```
