## PR Checklist

- [ ] I have run `docker compose config` and the compose configuration resolves without errors.
- [ ] If I changed `default.env` or `default.en.env`, I updated the other file in sync so both templates contain the same environment variables and versions.
- [ ] I exported `docker compose config > compose-stack.yaml` and reviewed the diff before submitting.
