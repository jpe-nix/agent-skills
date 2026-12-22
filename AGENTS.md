# Agent instructions

- This repository holds the agent skills for Nix work in the jpe-nix
  organization. Skills that several organizations share live in
  [`jpe-ai-agents/agent-skills`](https://github.com/jpe-ai-agents/agent-skills).
- Its [AGENTS.md](https://github.com/jpe-ai-agents/agent-skills/blob/main/AGENTS.md)
  holds the rules for adding, trimming, pinning and versioning a skill. Follow
  them here.
- Our own skills go in `packages/nix/.apm/skills/<name>/`. Third-party skills
  are pinned in `packages/nix/apm.yml`.
- Check with `pre-commit run --all-files`.
- This repository is public: no hostnames, addresses or private names.
