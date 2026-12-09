# Marstek Venus E ESPHome configurations

ESPHome configurations and build instructions for firmware developed for Marstek Venus E hardware.

## Configurations

The `config/` directory contains the YAML templates provided for Venus 2, Venus 3 and Venus D, with Ethernet variants where supplied.

## Secrets

The configurations refer to three values in an ESPHome `secrets.yaml` file: `api_encryption_key`, `ota_password` and `ap_password`. Create that file locally and provide your own values before compiling. Do not commit `secrets.yaml` or publish installation-specific credentials.

## Build

Use the ESPHome version and build environment used for the firmware release you are documenting. From the directory containing the chosen configuration, compile with:

```sh
esphome compile config/<configuration-file>.yaml
```

Record the exact ESPHome version, external components, and build dependencies for each published firmware release. If a configuration uses external components, make their exact source and version or commit available alongside the release.

ESPHome version used for compilation: 2024.12.0

## License

The ESPHome C++ runtime is distributed under GPL-3.0. See the [ESPHome license](https://github.com/esphome/esphome/blob/dev/LICENSE) and the [GNU GPLv3 text](https://www.gnu.org/licenses/gpl-3.0.html). Check and document the licenses of any additional components included in a firmware build.
