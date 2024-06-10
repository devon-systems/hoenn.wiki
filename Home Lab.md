## Services
| Service          | Description                       | Source/Runtime                       | Domain                           |
|------------------|-----------------------------------|--------------------------------------|----------------------------------|
| Nix Binary Cache | LAN cache for nix derivations.    | nix-serve (nixpkgs)                  | https://nixcache.raffauflabs.com |
| Navidrome        | SubSonic-compatible music server. | nix-container (nixpkgs)              | https://music.raffauflabs.com    |
| Plex             | Music, TV, and Movie streaming.   | OCI: plexinc/pms-docker:public       | https://plex.raffauflabs.com     |
| Audiobookshelf   | Podcasts & audiobooks.            | OCI: advplyr/audiobookshelf:latest   | https://podcasts.raffauflabs.com |
| FreshRSS         | RSS & News reader.                | OCI: freshrss/freshrss:latest        | https://news.raffauflabs.com     |
| Transmission     | BitTorrent.                       | OCI: linuxserver/transmission:latest | Tailnet                          |
| Samba            | LAN file shares.                  | nixpkgs                              | Tailnet                          |
| Nginx            | Reverse proxy.                    | nixpkgs                              | Tailnet                          |
| Ollama           | Runs opensource LLMs.             | nixpkgs                              | Tailnet                          |