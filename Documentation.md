# Pillars
## Naming

Pillar naming *must* follow the following naming: `priority-module-name[-sub-name].sls`, where:
- `priority`: Integer between `000` and `999`
- `module-name`: Name of the module containing the pillar
- `sub-name`: Optional name, used to succinctly describe the pillar content

Examples:
- `000-docker-gcf-entrypoint.sls`: Entrypoint section of docker-gcf itself
- `500-module-apache2.sls`: Apache2 module pillars
- `750-docker-nextcloud-server-posgresql.sls`: Postgresql section of docker-nextcloud-server

## Priority

Pillars are loaded in ascending alphabetical order (from `000` to `999`).

Priorities *must* follow this scheme:
- `000`: Values not requiring any other pillar, like default values or constants.
- `001`-`499`: Values computed from previously defined pillars. User pillars are **not** loaded yet. Those values **can** be overridden by user.
- `500`: Runtime user defined pillars are loaded at this point.
- `501`-`999`: Values computed from previously defined pillars. User pillars **are** loaded. Those values can **not** be overridden by user.

It is suggested and recommended to set priority in the middle of the interval you want. For example, if you need to add pillars after user values, a priority of `750` should be preferred.

# States
## Naming

States must follow the pillars naming.

## Priority

States are applies in ascending alphabetical order (from `000` to `999`).

There's no particular scheme for pillar, except it should default to `500` if there's no requirements on other modules or states. Check other modules documentation to see what they are doing and when.