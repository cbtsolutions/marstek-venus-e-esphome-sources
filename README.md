# Marstek Venus E ESPHome Configurations

ESPHome configurations and build instructions for firmware developed for Marstek Venus E hardware. This project is independent and is not affiliated with or endorsed by Marstek or ESPHome.

## Configurations

The standard, non-Ethernet Marstek Venus E 3.0 module uses:

- [`config/marstek3-template.yaml`](config/marstek3-template.yaml)

Other templates are included for Venus 2, Venus 3 Ethernet, and Venus D hardware.

## Build the Standard Venus E 3.0 Firmware

The reported ESPHome version used to compile the standard Venus E 3.0 firmware is **2024.12.0**.

From the repository root, install that version and compile the configuration:

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install "esphome==2024.12.0"
esphome compile config/marstek3-template.yaml
```

The configuration uses secrets for installation-specific values. Create a local `config/secrets.yaml` containing the values required by the selected YAML file. Use your own API encryption key and access point password. Do not commit `secrets.yaml` or publish installation-specific credentials.

## License Information

The ESPHome C++ runtime compiled into the firmware is distributed under the GNU General Public License version 3 (GPL-3.0). The ESPHome project license identifies its Python code and other parts as MIT-licensed.

- [ESPHome source and license for version 2024.12.0](https://github.com/esphome/esphome/tree/2024.12.0)
- [GNU GPL version 3 text](https://www.gnu.org/licenses/gpl-3.0.html)

Check the license terms of any additional software included in a firmware build.
