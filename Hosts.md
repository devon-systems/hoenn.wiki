| Host    | lavaridge            | petalburg               | rustboro               |
|---------|----------------------|-------------------------|------------------------|
| Model   | Framework Laptop 13  | Lenovo Yoga 9i Gen 8    | ThinkPad T440p         |
| Display | 13.5" 2256x1504 60Hz | 14" 2880x1800 90hz OLED | 14" 1920x1080 60hz     |
| CPU     | AMD Ryzen 7640U      | Intel Core i7-1360P     | Intel Core i5-4210M    |
| RAM     | 32GB DDR5-5600Mhz    | 16GB LPDDR5-5200Mhz     | 16GB DDR3L-1600Mhz     |
| GPU     | AMD Radeon 760M      | Intel Iris Xe Graphics  | Intel HD Graphics 4600 |
| Storage | 1TB Sk hynix P41     | 512GB M.2 PCIe 4.0      | 512GB SATA SSD         |
| Desktop | Hyprland             | Sway (tablet mode)      | Sway                   |

| Host    | fallarbor              | mauville                |
|---------|------------------------|-------------------------|
| Model   | Framework Laptop 13    | Custom Mini-ITX Desktop |
| Display | 13.5" 2256x1504 60Hz   | 34" 3440x1440 160Hz VA  |
| CPU     | Intel Core i5-1135G7   | AMD Ryzen 5 2600        |
| RAM     | 16GB DDR4-3200Mhz      | 16GB DDR4-3200Mhz       |
| GPU     | Intel Iris Xe Graphics | AMD Radeon Rx 6700      |
| Storage | 512GB M.2 PCIe 3.0     | 1TB M.2 PCIe 3.0        |
| Desktop | Hyprland               | Sway                    |

## mauville

### Services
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