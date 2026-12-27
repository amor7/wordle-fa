# Wordle Farsi

**[فارسی](README.fa.md)**

A Persian word-guessing game in the style of Wordle, with a full admin panel. The game and the panel are in Persian.

## Features

- Create and edit words, and set the period in which each word is active
- Automatic daily word selection
- Word bank, plus a separate dictionary that checks whether a guess is a real word
- Statistics and analytics
- One-command installation on Ubuntu, with HTTPS

**Built with:** Next.js, React, TypeScript, Prisma, SQLite, Tailwind CSS

## Install on a server (one command)

On a fresh Ubuntu 22.04 or 24.04 server, as root:

```bash
git clone https://github.com/amor7/wordle-fa.git
cd wordle-fa
GAME_DOMAIN=wordle.example.com \
ADMIN_DOMAIN=admin.example.com \
LETSENCRYPT_EMAIL=you@example.com \
./scripts/install.sh
```

If you are not logged in as root, put `sudo` at the start of the same command: `sudo GAME_DOMAIN=... ./scripts/install.sh`.

The script:

- installs Node.js, Nginx and Certbot, and sets up the firewall
- creates a separate system user and installs the packages
- runs the database migrations, and loads the word bank and the dictionary
- creates the first super admin account
- builds the app and sets up the systemd service and Nginx
- gets a free Let's Encrypt certificate that renews automatically
- adds the cron job that picks the daily word

At the end it prints the addresses and the super admin password. **The password is shown only the first time, so write it down.**

If you have only one domain, leave out `ADMIN_DOMAIN`. The admin panel is then available at `/admin` on the game's domain.

### Update

Run the same script again after `git pull`. It does not touch `.env`, the database or the SSL certificate. It only updates the packages, the migrations and the build, and then restarts the service.

```bash
git pull
GAME_DOMAIN=wordle.example.com ADMIN_DOMAIN=admin.example.com LETSENCRYPT_EMAIL=you@example.com ./scripts/install.sh
```

Use the same domains and email as the first time.

## Local development

Create a `.env` file:

```env
DATABASE_URL="file:./dev.db"
JWT_SECRET="any-long-random-string"
ROTATE_SECRET="another-long-random-string"
```

Then run:

```bash
npm install
npx prisma migrate dev
npm run db:seed
npm run dev
```

The site runs at [http://localhost:3000](http://localhost:3000). The database is seeded once, and the super admin password is printed at that point, so check the terminal output.

## Author

**amor** · [t.me/amor_xo](https://t.me/amor_xo)
