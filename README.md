# Ansible Role: Immich

Deploys [Immich](https://immich.app) with Docker Compose. The server and machine learning containers run as the unprivileged `commandah` account instead of root, with Intel GPU acceleration (Quick Sync for transcoding, OpenVINO for machine learning).

## Requirements

- Docker with the Compose plugin
- An Intel GPU available at `/dev/dri`, and the host groups `render` and `video`
- Root privileges: set `become: true` on the play, the role does not set it itself
- If the library is on its own disk, mount it at `immich_upload_location` before the role runs

## Role Variables

| Variable | Default | Description |
|---|---|---|
| `immich_db_password` | none, **required** | Password of the Postgres user. Use only `A-Za-z0-9` |
| `immich_version` | `v4.0.0` | [Release](https://github.com/immich-app/immich/releases) of the server and machine learning images |
| `immich_app_dir` | `/home/{{ ansible_user }}/immich-app` | Directory for the Compose project, database and caches |
| `immich_upload_location` | `{{ immich_app_dir }}/library` | Directory for photos and videos |
| `immich_timezone` | `America/Chicago` | Time zone of the containers |

Changing `immich_db_password` does not change the password in an existing database. Change it in Postgres first.

## What the role does

- Sets `vm.overcommit_memory` to `1` on the host, as recommended for Redis
- Creates the `commandah` system account and `immich` group, without login or Docker access
- Installs `docker-compose.yml` and `.env`
- Creates the library, `cache` and `model-cache` directories, owned by `commandah`
- Starts the containers

Immich listens on port `2283`.

## Upgrading

1. Read the release notes and back up the database.
2. Compare the release's `docker-compose.yml` with `files/docker-compose.yml`. The Postgres and Valkey versions are set there, not by `immich_version`.
3. Change `immich_version` and run the playbook.

## Dependencies

Collections:

- `ansible.posix`
- `community.docker`

## Example Playbook

```yaml
- hosts: immich
  become: true
  vars:
    immich_db_password: "{{ vault_immich_db_password }}"
  roles:
    - immich
```

## License

MIT, see [LICENSE](LICENSE).

`files/docker-compose.yml` and `templates/docker-compose.env.j2` are based on files from [Immich](https://github.com/immich-app/immich), which is licensed under AGPL-3.0.
