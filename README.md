![Status - Incubating](https://img.shields.io/static/v1?label=Status&message=Incubating&color=FEFF3A&style=for-the-badge)
# Connected Vehicle Emergency Dataset Specification (CVED)

[![License](https://img.shields.io/badge/License-MPL%202.0-blue.svg)](https://opensource.org/licenses/MPL-2.0)

### Maintainers

Ulf Björkengren - Ford Motor Company

Tim VanGoethem - Emergency Safety Solutions

Lawrence Williams - Lidar Saving Lives Public Safety Coalition

## Connected Vehicle Emergency Dataset (CVED)
This COVESA project develops a vehicle emergeny dataset.
The data model used to represent it is the [HIM Data profile](https://covesa.github.io/hierarchical_information_model/#him-data-profile).
This datamodel uses the vspec syntax to define the CVED tree found in the spec folder.
The changes between the CVED versions, starting from the VEDS dataset, are described in the [CVED version logbook](CVED_Logbook.md).

## CVED export
The vspec format can be exported to other formats using the COVESA [VSS-tools](https://github.com/COVESA/vss-tools) exporter.
However, the VSS-tools exporter only supports the HIM VehicleData profile therefore a modified version must be used that also supports other HIM profiles.
This extended VSS-tools exporter is found [here](https://github.com/UlfBj/vss-tools/tree/him-support).
The exporter CLI is as is described in the documentation extended with a --profile <profile-name> parameter, else it is identical with the upstream exporter CLI.

### How to install and use the extended VSS-tools exporter
- Install venv in a folder that is included in the PATH env variable (this is done once):
  - $ python -m venv .venv
- Activate venv:
  - $ source .venv/bin/activate
- if venv has been configured for the standard vss-tools exporter:
  - (.venv)$ pip uninstall vss-tools -y
- Configure venv for the extended vss-tools exporter:
  - (.venv)$ pip install git+https://github.com/ulfbj/vss-tools.git@him-support
- Export the CVED tree to YAML:
  - Go to the CVED root folder
  - (.venv)$ vspec --profile data export yaml -s spec/CVED_Specification.vspec -o CVED_Specification.yaml
- Terminate venv:
  - (.venv)$ deactivate

The CVED_Specification YAML tree file is now available in the root folder.

Next time the exporter will be used it is sufficient with the "source .venv/bin/activate" and "deactivate" commands.

## Contributors
CVED is an open standard and we invite anybody to contribute. Currently CVED contains - among others - significant  contributions from

 - [Ford Motor Company](https://www.ford.com/)
