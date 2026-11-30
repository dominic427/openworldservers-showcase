# OpenWorldServers.com - Community Game Server Directory


<p align="center">
  <img src="https://go-skill-icons.vercel.app/api/icons?i=nextjs,postgresql,docker,cloudflare,js&theme=dark" alt="Technologies"/>
</p>
<p align="center">
  <a href="https://openworldservers.com"><strong>Visit the Live Site</strong></a>
</p>
<h3 align="center">Quick Bookmarks</h3>

<p align="center">
  <a href="#project-overview">Overview</a> ·
  <a href="#features-functionality">Features</a> ·
  <a href="#technical-architecture">Architecture</a> ·
  <a href="#development-challenges">Challenges</a> ·
  <a href="#project-demonstration">Demonstration</a> ·
  <a href="#ongoing-development">Ongoing Development</a>
</p>

## Project Overview


<p align="center">
  <img width="47.5%" src="ss1.png" alt="OpenWorldServers homepage"/>
  <img width="47.5%" src="ss2.png" alt="OpenWorldServers interface"/>
</p>



[Openworldservers.com](https://Openworldservers.com) is a server directory for the very new [OpenWorld](https://www.play-openworld.com/) game currently in alpha. I discovered it via an Instagram ad and was hooked. 

After playing it for a bit, i went to make a server using my pterodactyl server. It was then i realized that an egg for it didn't exist. After throwing one together and getting it working, my first thought was to make the first big public server for the game. 

But after some more consideration, i realized a big issue: How would people even find that server? That's when the idea of a much more meaningful contribution to the game came to light. A server directory for anyone to upload their servers and for players to find communities to join!

## Features & Functionality

### Server Listings
- Front page will be servers, listed by active players, as well as a few featured server spots that could be sold to communities for promotion.

### Discovery
- Search box, as well as filtering by tags each server listing can add to their page

### Accounts
- Account creation / linking using Google Oauth, for people who wish to list their own servers, and for people who want to interact further with pages (see Comments & Voting)

### Moderation
- Currently, submitted servers are not listed until reviewed by an Admin for explicit or malicious content. Comments & pages will also be able to be reported for the same potential issues. 

### Submissions
- Submissions require a test i made to be successful, which pings the provided server ip at specific ports to grab packets of data, which are deciphered to determine player count. A test of ownership include changing the MOTD of the server to a pre-generated phrase, which will prove ownership of the server when verified via the site.

### Comments & Voting
- Each server will have a rating, similar to the "karma" feature of Reddit, of a positive or negative value which any member can vote on per page. That, and each page will have a comment section allowing users to comment about the community or server on each listing.

## Technical Architecture

- Next.js, PostgreSQL, Docker, authentication and Cloudflare Tunnel.
- make diagram

### Next.js
- This was chosen primarily for its simplicity, and my own familiarity with JS

### PostgreSQL
- Also chosen because I've used it before, and there's nice docker containers for a web dashboard for interacting with the SQL database of the site.

### Docker
- a no brainer, allowing me to have a small set of containers to run the site not only makes it very simple to host, but lets the site and its parts live within my portainer ecosystem which makes it easier to interact with my other tools and systems, as well as being easier to manage.

### Google Oauth
- I think Google sign in is by far the *easiest* for users, and for me. This is because I don't have to rely on holding user emails and passwords, instead i just interact with ID's supplied by google.

### Cloudflare Tunnel
- Due to this project being something I intended to no only be public, but the top result for a games server directory, I understood It's a much wiser decision to have Cloudflare help prevent bots and attacks rather than relying on my own Nginx manager docker container. Gotta be humble

## Development Challenges
- reaching out to dev, cloudflare for something *this* public, google oauth

## Project Demo/Presnetation
- narrated video one minute walkthrough 

## Ongoing Development

