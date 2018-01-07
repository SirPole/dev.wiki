# Common requirements
Make sure you have your private SSH key in a `~/.ssh/id_rsa` file. Your whole `~/.ssh` directory is mounted and the key used by git client to clone packages. If you don't have any, create one. 

Set this key to your accounts on [GitHub](https://github.com/settings/keys) and [GitLab](https://git.antstudio.cz/profile/keys). 

**SSH key is required.**

&nbsp;

Optionaly, generate your [GitHub access token](https://github.com/settings/tokens). Although it's not required, you may find yourself unable to download composer packages when Github's API limit is reached.

&nbsp;

If you wish to use familiar cli tools from your native shell, clone this repo and add `interpreters/<system>` directory to your PATH. All available tools are documented on [their own page](Commands-and-CLI-tools).

# Linux
Install Docker CE and docker-compose according to official docs ([Ubuntu](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/), [Debian](https://docs.docker.com/engine/installation/linux/docker-ce/debian/), [Fedora](https://docs.docker.com/engine/installation/linux/docker-ce/fedora/), [CentOS](https://docs.docker.com/engine/installation/linux/docker-ce/centos/)). 

_Ubuntu users should use `zesty` (17.04) for apt sources, should they encounter issues during install._

Add $USER to group docker using `sudo usermod -aG docker $USER`, so you can run it without `sudo`.

Set GITHUB_KEY environment variables by editing your `~/.bash_profile`. Add `export GITHUB_KEY=<yourkey>`

For optional cli tools, add path to `interpreters/unix` directory to `/etc/environment` or `~/.bash_profile` file. When run with `sudo`, they properly execute as root (should not be needed).

# Windows
Install Docker for Windows according to [official docs](https://docs.docker.com/docker-for-windows/install/). It already comes with docker-compose.

In docker settings, enable drive share for docker to be able to use mounted volumes. 

_Even if you have your projects on different partition, enable it for C: partition as well, since databases, ssh settings and caches are mounted to your home directory._

You may also expose docker daemon without TLS, if you want phpstorm to be able to connect to it...

Press `Win+X`, then select `System`, `Advanced system settings`, `Advanced` tab and `Environment variables` button at the bottom. Add new user environment variable GITHUB_KEY.

For optional cli tools, add path to `interpreters/windows` directory to your PATH variable, follow [this tutorial](https://www.howtogeek.com/118594/how-to-edit-your-system-path-for-easy-command-line-access/)

# MacOS
Install Docker for Mac according to [official docs](https://docs.docker.com/docker-for-mac/install/). It already comes with docker-compose.

Set GITHUB_KEY environment variables by editing your `~/.bash_profile`. Add `export GITHUB_KEY=<yourkey>`

For optional cli tools, add `export PATH="/path/to/cloned/repo/interpreters/unix:$PATH"` to `~/.bash_profile`
**TODO enviroment variables**