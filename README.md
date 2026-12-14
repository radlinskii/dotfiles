# dotfiles

This repo holds configuration files for tooling I use regularly while working on MacOS

> Neovim and some other parts of the setup are also used on Windows.

## Usage

### 1. be sure you have git installed

```sh
git --version
```

### 2. clone the repo

```sh
git clone git@github.com:radlinskii/dotfiles.git
```

### 3. once inside the repo's folder run the install script

```sh
./scripts/install.sh
```

To only run parts of `install.sh` responsible for specific configurations pass flags to it:

- for linking config files run it with flag `-l` or `--link`.
- to only configure `MacOS` specific settings run it with flag `-m` or `--mac`.
- to only install `Homebrew` packages run it with flag `-b` or `--brew`.

Example usage: `./scripts/install.sh -l -b`

### 4. manually adjust the git config

```sh
git config --global user.name "Your Name"  # your name on commits
git config --global user.email "Your Email" # your email on commits
```

Add the following to `~/.gitconfig`:

```ini
[diff]
    tool = nvimdiff
[difftool]
    prompt = false
[difftool "nvimdiff"]
    cmd = "nvim -d \"$LOCAL\" \"$REMOTE\""
[merge]
    tool = nvimdiff
[mergetool]
    prompt = true
[mergetool "nvimdiff"]
    cmd = "nvim -d \"$LOCAL\" \"$REMOTE\" \"$MERGED\" -c 'wincmd w' -c 'wincmd J'"
```

### 5. put local-machine-specific shell configuration and secret env vars in `~/.local_zshrc.sh`

This file is sourced by `.zshrc` and should contain secrets (API keys, tokens) and machine-specific configuration that should not be shared publicly.

```sh
nvim ~/.local_zshrc.sh
```

### 6. Even more tooling

To install necessary tooling run `./scripts/install.sh -b` to install all of the tools listed in the Brewfile.

Other environments to setup:

[node & npm](https://nodejs.org/en/download/package-manager), [go](https://go.dev/doc/install), [rust](https://www.rust-lang.org/tools/install), and `python`.

### 7. [lazygit](https://github.com/jesseduffield/lazygit) setup within nvim using [lazygit.nvim](https://github.com/kdheepak/lazygit.nvim) might require [neovim-remote](https://github.com/mhinz/neovim-remote)

Setting up `nvr` might require assigning environment variable `NVIM_LISTEN_ADDRESS`.
Value could be `localhost:6789` as it is the default value that `nvr` tries to connect to.

## Linux setup (Debian/Ubuntu)

The `linux-setup.sh` script bootstraps a new Debian/Ubuntu machine (LXC container, VM, or bare metal) with the full setup (zsh, ohmyzsh, neovim, fzf, lazygit, tmux, node/nvm, tree-sitter).

From a **Proxmox host**, push the script into a running container and execute it:

```sh
CT_ID=999
pct push $CT_ID ./linux-setup.sh /root/setup.sh
pct exec $CT_ID -- sh -c "CT_ID=$CT_ID PROXMOX_HOST=$(hostname) bash /root/setup.sh"
```

> `pct push` copies files from the Proxmox host directly into the container's filesystem through the Proxmox API. `pct exec` runs commands inside the container.

## Linux servers and containers (`linux-setup.sh`)

`linux-setup.sh` sets up my shell on Debian/Ubuntu machines (zsh + these configs, oh-my-zsh, nvim, fzf, lazygit, ripgrep, nvm/Node, the `en_US.UTF-8` locale). It clones the `proxmox` branch to `~/dotfiles` and symlinks the configs into it. Safe to re-run; works as root or with sudo.

```sh
bash linux-setup.sh                    # e.g. on a new VM
UPDATE_TOOLS=1 bash linux-setup.sh     # also upgrade fzf/lazygit/rg to the latest release
```

On my Proxmox host and its containers it's run by the Ansible playbook `ansible/dotfiles.yml` in my `homelab-ops` repo, which reads the script's output. When changing the script, keep these compatible (or change the playbook with them):

- exit code 0 = success, anything else = failed
- the last line is `CHANGES: <n>`, the number of things the run changed (no colors): report every change with `changed()`, not `ok()`; without the line the playbook marks the run FAILED
- warnings go to stderr as lines starting with ` !! ` (`warn()`), the playbook counts them
- the `### Summary` header: the playbook shows the output from there on
- the env vars `CT_ID`, `PROXMOX_HOST`, `UPDATE_TOOLS`

## License

MIT - see [LICENSE](LICENSE) file
