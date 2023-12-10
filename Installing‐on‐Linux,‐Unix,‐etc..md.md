# Installing on Linux, Unix.

## Manual Installation
Under *nix, the easiest way to install git-flow is using Rick Osborne's
excellent git-flow installer, which can be run using the following command:

For the develop version:

	$ wget -q  https://raw.githubusercontent.com/GildasLD/gitflow-avh/develop/contrib/gitflow-installer.sh && sudo bash gitflow-installer.sh install develop; rm gitflow-installer.sh

Option for `cURL` downloading:

	$ curl --silent --location  https://raw.githubusercontent.com/GildasLD/gitflow-avh/develop/contrib/gitflow-installer.sh --output ./gitflow-installer.sh

For the stable release:

	$ wget -q  https://raw.githubusercontent.com/GildasLD/gitflow-avh/develop/contrib/gitflow-installer.sh && sudo bash gitflow-installer.sh install stable; rm gitflow-installer.sh
