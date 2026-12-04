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
  <a href="#features--functionality">Features</a> ·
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

#### Server Listings
- Front page will be servers, listed by active players, as well as a few featured server spots that could be sold to communities for promotion.

#### Discovery
- Search box, as well as filtering by tags each server listing can add to their page

#### Accounts
- Account creation / linking using Google Oauth, for people who wish to list their own servers, and for people who want to interact further with pages (see Comments & Voting)

#### Moderation
- Currently, submitted servers are not listed until reviewed by an Admin for explicit or malicious content. Comments & pages will also be able to be reported for the same potential issues. 

#### Submissions
- Submissions require a test i made to be successful, which queries the provided server over UDP and parses its response packets to determine the MOTD. A test of ownership include changing the MOTD of the server to a pre-generated phrase, which will prove ownership of the server when verified via the site.

#### Comments & Voting
- Each server will have a rating, similar to the "karma" feature of Reddit, of a positive or negative value which any member can vote on per page. That, and each page will have a comment section allowing users to comment about the community or server on each listing.

## Technical Architecture

```mermaid
flowchart TD
    U[Website Visitors] <--> CF[Cloudflare]
    CF <--> CT[Cloudflare Tunnel]

    subgraph Homelab
        subgraph Docker Environment
            APP[Next.js Application]
            DB[(PostgreSQL)]
            QUERY[Custom UDP Query Utility]

            APP <--> DB
            APP <--> QUERY
        end

        P[Portainer] -. Manages .-> APP
        P -. Manages .-> DB
    end

    CT <--> APP
    APP <--> G[Google OAuth]
    QUERY <-->|UDP Requests & Responses| S[OpenWorld Game Servers]
```

###### Architecture diagram created using Mermaid with assistance from ChatGPT, based on my project's existing infrastructure.

#### Next.js
- This was chosen primarily for its simplicity, and my own familiarity with JS

#### PostgreSQL
- Also chosen because I've used it before, and there's nice docker containers for a web dashboard for interacting with the SQL database of the site.

#### Docker
- A no-brainer, allowing me to have a small set of containers to run the site not only makes it very simple to host, but lets the site and its parts live within my portainer ecosystem which makes it easier to interact with my other tools and systems, as well as being easier to manage.

#### Google Oauth
- I think Google sign in is by far the *easiest* for users, and for me. This is because I don't have to store or manage user passwords myself, instead relying on authentication and unique account identifiers provided by Google.

#### Cloudflare Tunnel
- Due to this project being something I intended to no only be public, but the top result for a games server directory, I understood It's a much wiser decision to have Cloudflare help prevent bots and attacks rather than relying on my own Nginx manager docker container. Gotta be humble

## Development Challenges

#### Recognizing Cloudflare was needed
Realizing my infastructure isn't perfect, and a DDOS attack would bring down a LOT more than just this site, I decided to implement a Cloudflare tunnel to ideally minimize this. Since I did not know how to do this prior, I had to spend a lot of time watching tutorials and asking for help from people who knew Cloudflare better in order to get this all set up. But overall, not too hard of a challenge to overcome.

#### Verifing Ownership
This was a unique problem. I thought about how domain registrars can verify website ownership thru DNS records, I can verify server ownership by requiring the server owner to change the MOTD (Message Of The Day) of the server to a phrase I generate. This is important, but also hard for one big reason. I had no clue how to access the MOTD of the server, outside of viewing it in the game. Essentially, I look at what data the server was giving out over the port its advertising to, transform it into something readable, and check what it says to see if it matches. This was a whole afternoon of work. More technically I:
- Captured the UDP network traffic associated with querying an OpenWorld server.
- Identified a 1,040-byte UDP request sent to advertised port, containing an OWMU signature.
- Examined the server's 73-byte response and identified readable strings containing the server name, MOTD, and game version. (main breakthrough)
- Compared response packets before joining the server, while connected, and after disconnecting. This let me identify the player count as a 16-bit little endian integer at a specific byte offset.
- Developed a Node.js implementation that replicated the original request, validated the response, and parsed the relevant information.
- Tested the implementation inside a Docker container and successfully retrieved live server information.

Prior to all of this, I did try reaching out to the developer of OpenWorld, but after 2 weeks of no response I had to find my own way to get the information I needed.

With this reverse-engineering completed, I wrote another script to generate a string of characters and put it into a silly MOTD from a list of about 10 different phrases, which the server owner would have to then use to verify ownership. Upon testing, this workflow proved very functional.

## Project Demonstration

<p align="center">
  <a href="https://www.youtube.com/watch?v=-P7YkhS7M1M" target="_blank">
    <img width="75%" src="https://img.youtube.com/vi/-P7YkhS7M1M/maxresdefault.jpg" alt="Watch Project Demonstration"/>
  </a>
  <br>
  <a href="https://www.youtube.com/watch?v=-P7YkhS7M1M" target="_blank">
    <strong>Watch the Project Video Above, or by clicking Here!</strong>
  </a>
  <br>
  <sub>Ctrl + Click to open in a new tab.</sub>
</p>

## Ongoing Development

OpenWorldServers is still in active development, alongside
the development of OpenWorld itself.

### Roadmap

- [x] Deploy the public website
- [x] Reverse-engineer OpenWorld's server query protocol
- [x] Develop and test a custom UDP query utility
- [x] Develop and test MOTD-based ownership verification
- [ ] Change log-in status to be more apparent
- [ ] Complete server submission and ownership verification
- [ ] Implement community voting and comments
- [ ] Expand search and tag-based filtering
- [ ] Implement featured server placements
- [ ] Publish an open-source Pterodactyl egg for OpenWorld
- [ ] Gather feedback from the game's community
