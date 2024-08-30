Just some short info:
* I forked the original repo, because cathiele does not seem to be active at the moment.
* I also needed my own fork of cathiele/goecharger.
* I used [go-eCharger-API-v1](https://github.com/goecharger/go-eCharger-API-v1) to look things up.
* hassfest is currenly failing because it does not understand the requirement in manifest.json, see [home-assistant/actions/issues/92](https://github.com/home-assistant/actions/issues/92). I've also [asked](https://community.home-assistant.io/t/hassfest-github-action-complains-about-requirements-taken-from-github/765384) in the Home Assistant Community Forum about this.
* It works on my go-eCharger (serial number CM-02-xxxxxx, firmware version 042.0).