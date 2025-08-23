# Dev Log

## August 23, 2025

PuTTYgen SSH Keys Generation
- Used [tutorial](https://www.ssh.com/academy/ssh/putty/windows/puttygen) for setting up SSH key generation on Windows
- Installed [PuTTY .msi](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
- Opened PuTTYgen and generated key w/passphrase

DigitalOcean Droplet Setup
- Followed this recommended droplet setup [guide](https://docs.digitalocean.com/products/droplets/getting-started/recommended-droplet-setup/)
- Connected via Putty, using [guide](https://docs.digitalocean.com/products/droplets/how-to/connect-with-ssh/putty/)
- Wasn't able to setup user correctly using droplet setup guide, so used this [instead](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-sudo-enabled-user-on-ubuntu)
- Copying over SSH key folder from root to non-root user
  - `sudo mkdir /home/<username>/.ssh`
  - `sudo chmod 700 /home/<username>/.ssh`
  - `sudo cp /root/.ssh/authorized_keys /home/<username>/.ssh/authorized_keys`
  - `sudo chown -R <username>:<username>/home/<username>/.ssh`
  - `sudo chmod 600 /home/username/.ssh/authorized_keys`
- Setup monitoring and alerts via [guide](https://docs.digitalocean.com/products/monitoring/getting-started/quickstart/)
- Installed dotnet runtime: `sudo apt-get update && \ sudo apt-get install -y dotnet-sdk-9.0`
- Installed git via [guide](https://docs.github.com/en/get-started/git-basics/set-up-git)

GitHub Deploy Setup - SSH Keys
- Generated SSH keys on Windows: `ssh-keygen`
- Remoted into DO Droplet, opened `./ssh/authorized_keys` file, and added newly generated public key on newline
  - Tested connecting to Droplet w/PuTTy and newly generated private key file (after converting to .ppk)
- Went to project repo > Settings > Secrets and variables > Actions > Repository Secrets
  - added BOT_TOKEN (actually just pasted the entire appsettings.json file), HOST (droplet IP), KEY (newly generated private key), and USERNAME (droplet username where public key is stored)

GitHub Actions Workflow
- Was able to get code to deploy to DO Droplet, however...
  - GitHub job had to be cancelled manually because once I run the application with `dotnet run`, it keeps running and the GitHub actions script does not move onto the next step


## August 18, 2025
- Refactored the code to use discord.net instead of Netcord since it has more tutorials and more beginner friendly docs
- Refactored "Ping" slash command to its own module, and configuration loading to its own method
- Read up a little about Tasks and Await/Async
- Got stuck with Assembly and registering slash commands without dependency injection; had to use gemini ai to generate sample code that shows how to register slash commands to the discord bot
- Plan now is to become more familiar with dependency injection, event handling, etc

## August 17, 2025
- Attempted to refactor Netcord project to make it more modular (separate commands to its own module, refactor setup code out of main method, etc)
  - Was unable to understand Netcord documentation or C# enough to be able to refactor the code

## August 16, 2025
- Initialized Netcord project
  - Had difficulties with reading secrets (bot token)
  - Had issues understanding Visual Studio UI (ended up switching to VSCode)
