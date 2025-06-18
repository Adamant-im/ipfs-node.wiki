- You will need Node.js v22.16.0 (You can install via nvm: https://github.com/nvm-sh/nvm):
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
nvm install v22.16.0
nvm use v22.16.0
```

- Cloning and building node:
```bash
git clone https://github.com/Adamant-im/ipfs-node.git
cd ipfs-node 
npm i
npm run build
```

- Running node with [pm2](https://github.com/Unitech/pm2) process manager:
```bash
npm i -g pm2
pm2 start dist/index.js --name="IPFS node"
```
