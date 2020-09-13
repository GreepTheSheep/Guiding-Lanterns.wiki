## Selfhosting is now possible!
But it's not 100% done, so it's normal to have bugs and errors.

***
To create yourself an instance of The Guiding Lanterns for yourself, you will need
* A Linux Operating System, because Windows is not supported, but it's works on it
* Build tools (for SQLite database) `apt install build-essentials` on Debian
* Node.js
* Git
* A good knowledge

Steps:

If you have a data folder:
```
apt install -y curl 
curl -sL https://deb.nodesource.com/setup_lts.x | bash -
apt install -y nodejs build-essential
apt install -y git ffmpeg graphicsmagick speedtest-cli
npm i -g pm2
git clone https://github.com/Guiding-Lanterns/Guiding-Lanterns
cd Guiding-Lanterns
read -n1 -r -p "Put the data folder though (S)FTP then press a key" key
sudo npm i
nano data/config.json
pm2 start bot.ecosystem.config.js
```

If you haven't a data folder:
```
apt install -y curl 
curl -sL https://deb.nodesource.com/setup_lts.x | bash -
apt install -y nodejs build-essential
apt install -y git ffmpeg graphicsmagick speedtest-cli
npm i -g pm2
git clone https://github.com/Guiding-Lanterns/Guiding-Lanterns
cd Guiding-Lanterns
sudo npm i
node selfhost-install.js
pm2 start bot.ecosystem.config.js
```

***
As always, if you have problems with this, you can open an issue for helping us!