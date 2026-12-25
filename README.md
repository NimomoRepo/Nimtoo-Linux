<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo/nimtoo-logo-dark.png">
    <img src="logo/nimtoo-logo.png" alt="Nimtoo Linux" width="420">
  </picture>
</p>

<p align="center"><b>[The Art of Source Distros]</b></p>

> [!WARNING]
> Nimtoo is in early development. There is nothing to install yet.

## What is Nimtoo?

Nitmoo is a private (vibe codded) Linux distribution based off Exherbo & Gentoo Linux, made to be easy and fast, the way I see a good source based disribution !

So I asked Claude to make me Nimtoo, I mostly do the graphical part like this README you're reading. The logo is mine and pretty much anything front-end.

## Why?

Nimtoo Linux was made to fix the flaws I think Exherbo and Gentoo has.

- **Gentoo:** Python package manager, slow dependencies resolution, binary package, having to edit  files to install one package.
- **Exherbo:** Not so good documentation, systemd, Paludis has a lot of flaws and not up to date, expects the user to develop.
- **Nimtoo:** Easy to use distribution (installing isn't has easy though), installing packages is speaking english, no weird file editting, systemd free ! And so much more.
- **BE AWARE** *Nimtoo Linux is a distribution of my view of a good Linux source-based distribution, you may not like it*

## Lotus, the package manager

<p align="center">
  <img src="logo/lotus-logo-clear.png" alt="Lotus: source made easy" width="320">
</p>

Lotus is the package management tool for Nimtoo Linux, it's like speaking english ! Fast and written in C++, Lotus assures a nice experience, like driving a lamborghini.

```bash
lotus build firefox with wayland without telemetry
```

| Command | What it does |
|---|---|
| `lotus solve firefox` | Shows the full plan, changes nothing |
| `lotus determine ask firefox` | Lets you choose its features |
| `lotus build firefox` | Compiles and installs it |
| `lotus fix firefox` | Choose its features again, then upgrade it |
| `lotus remove firefox` | Uninstalls it |
| `lotus upgrade` | Upgrades everything |
| `lotus clean` | Removes what nothing needs any more |

## Status

- [x] Lotus builds, upgrades and removes packages
- [x] Works with the Gentoo and GURU package lists
- [ ] Starter system for installing Nimtoo
- [ ] Install guide
- [ ] Usability and upgrades

## Helping out

You do not need to help the distro, has Claude has it for the most part, but you can help in the graphical stuff, I do not want this distro to be known.

## Credits

- [Gentoo](https://www.gentoo.org) and GURU, for the packages
- [Paludis](https://paludis.exherbo.org), which the Lotus engine is a fork of

## License

N/A