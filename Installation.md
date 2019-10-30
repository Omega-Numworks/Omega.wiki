## Manually

![Up-to-date](https://img.shields.io/badge/Omega%20version-Lastest-green?style=for-the-badge&logo=git)

First of all, follow **step 1** [here](https://www.numworks.com/resources/engineering/software/build/). Then:

* For **n0100**:
```
git clone --recursive https://github.com/Omega-Numworks/Omega.git
cd Omega
make MODEL=n0100 clean
make MODEL=n0100
make MODEL=n0100 app_flash
make MODEL=n0100 epsilon_flash
```

* For **n0110**:
```
git clone --recursive https://github.com/Omega-Numworks/Omega.git
cd Omega
make MODEL=n0110 clean
make MODEL=n0110
make MODEL=n0110 app_flash
make MODEL=n0110 epsilon_flash
```

Important: Don't forget the `--recursive` tag, because Omega relies on submodules.

## With Omega CLI Installer `BETA`

![Up-to-date](https://img.shields.io/badge/Omega%20version-Lastest-green?style=for-the-badge&logo=git)

First of all, follow **step 1** [here](https://www.numworks.com/resources/engineering/software/build/). Then:

```
sudo pip install omega-cli
sudo omega-cli
```

## With Omega WEB Installer `BETA`

![Outdated](https://img.shields.io/badge/Omega%20version-Outdated%20(1.8)-orange?style=for-the-badge&logo=git)

[Click here and follow the steps!](https://omega-numworks.github.io/Omega-WEB-Installer/n0100/)

**Requirements**
- Google Chrome/Chromium
- The Numworks driver