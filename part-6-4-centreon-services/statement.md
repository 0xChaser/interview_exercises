# Part 6.4 — Centreon services from interfaces

Update the previous program to create a new service in Centreon for each interface. The service should be named after the interface name and should be associated with the specified host in Centreon.

- API doc: https://docs-api.centreon.com/api/centreon-web/23.10/#tag/Service/paths/~1configuration~1services/post
- Centreon Endpoint to call /configuration/services

## Environment

Nautobot and Centreon are reachable from this workspace. `NAUTOBOT_URL`, `NAUTOBOT_TOKEN`, `CENTREON_URL`, `CENTREON_USER`, `CENTREON_PASSWORD` and `CENTREON_TOKEN` are provided as environment variables.
