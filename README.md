# catos-starship-config

Default Starship prompt configuration for CatOS.

The package installs the same configuration as a system fallback and as the
new-user template:

```text
/usr/share/catos-starship-config/starship.toml
/etc/skel/.config/starship.toml
```

New users receive their own `~/.config/starship.toml` from `/etc/skel`. Existing
users keep their current Starship configuration. When an existing user has no
configuration and has not set `STARSHIP_CONFIG`, the CatOS Bash, Zsh and Fish
configuration packages use the system copy as a fallback.

To start customizing from the current system default:

```sh
install -Dm644 /usr/share/catos-starship-config/starship.toml \
  ~/.config/starship.toml
```

The prompt expects a Nerd Font. CatOS installs JetBrainsMono Nerd Font by
default.
