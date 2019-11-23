To check the smart contracts' roles you can use [check_roles.py](https://github.com/BrightID/Sponsorship-Subscriptions-SmartContracts/blob/master/scripts/check_roles.py).

The script will check the events associated with adding and removing `owner`, `pauser`, and `minter` roles and output in chronological order events that indicate that a role was added or removed.

## Steps
1. ``git clone https://github.com/BrightID/Sponsorship-Subscriptions-SmartContracts``
1. ``cd Sponsorship-Subscriptions-SmartContracts/scripts/``
1. ``pip install -r requirements.txt``
1. ``python check_roles.py``