## Download

- To **fix issues in an emergency**
```bash
git clone --recurse-submodules --branch omega-hotfix https://github.com/Omega-Numworks/Omega.git
```

- To **develop new features**, or to **fix minor issues**
```bash
git clone --recurse-submodules --branch omega-dev https://github.com/Omega-Numworks/Omega.git
```

## Versions

Please do **not** increment the version of `EPSILON_CUSTOM_VERSION` in the file `build/config.mak`. It will be made during the merge of your pull requests.

## Update submodules

```
git submodule update --remote --merge
```

Note: Do this only if you know what you're doing

## A badge for [TIPlanet](https://tiplanet.org/)

In profile > Edit signature, paste this:

```
[url=https://github.com/Omega-Numworks/Omega][imagewidth=550]https://github.com/Omega-Numworks/Omega-Design/raw/master/Omega-Signature.png[/imagewidth][/url]
```

![Badge](https://github.com/Omega-Numworks/Omega-Design/raw/master/Omega-Signature.png)