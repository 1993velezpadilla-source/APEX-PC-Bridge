# APEX PC Bridge

Public repository for a manually activated development bridge. Do not register your personal Windows host directly to this public repository.

## One-shot smoke test
1. Use a disposable Windows x64 virtual machine with no personal files, shared folders, clipboard sharing, saved credentials, or host access. Do not run as administrator or install a persistent service.
2. In this repository, open Settings > Actions > Runners > New self-hosted runner. Select Windows x64. Follow the official download and checksum verification commands.
3. Use the GitHub-generated registration command in the VM, adding `--ephemeral --labels apex-isolated`. Keep the registration token private. Decline installation as a service.
4. Start `run.cmd` in the VM.
5. In Actions, choose APEX PC Bridge - Smoke and use Run workflow on main as the repository owner.
6. Review the public job log. The test emits only a constant connection message and PowerShell major version. The runner deregisters after its single job. Destroy the VM when finished.

The workflow is manual-only, owner-gated, uses no checkout or repository token permissions, and does not read personal files. These settings are not a security sandbox: GitHub strongly discourages self-hosted runners on public repositories. The isolated VM is required for this configuration. A private repository is recommended for persistent development on a dedicated machine.

This bridge does not implement mouse, keyboard or live desktop streaming. No PC is connected until a runner is locally registered and started.

Official documentation: https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/add-runners
