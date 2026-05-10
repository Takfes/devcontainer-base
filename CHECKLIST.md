# Devcontainer Base — Open Items

## Bugs
- [ ] Fix MCP server installation in Dockerfile (installation currently failing)

## Missing Tools (Dockerfile)
- [ ] Add `eza` — modern `ls` replacement
- [ ] Add `dust` — disk usage analyzer
- [ ] Add `broot` — interactive tree navigator
- [ ] Add `mirrord` CLI (VS Code extension present; CLI missing from image)

## Configuration
- [ ] Configure DevSpace (workspace/pipeline config)
- [ ] Configure MCP servers (post-install config, env vars, auth)

## DevContainer
- [ ] Review and finalize VS Code extensions list

## Nice-to-Have
- [ ] Add shell prompt customization (oh-my-zsh or starship)
- [ ] Tidy up `.alias_git` — remove redundant entries, reorganize by category
- [ ] Create alias reference document (`aliases.md`)

## Documentation (Mandatory)
- [ ] Write `README.md` — project overview, usage, how to consume from another project
- [ ] Write architecture/tooling reference doc — design decisions and tool rationale

## Verification
- [ ] Manual smoke test — open container, confirm tools accessible, MCP servers connect
