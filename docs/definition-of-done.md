# Done When (Definition of Done)

An item is considered **done** only when all criteria below are met and each has a verifiable check anyone inspecting the repository can confirm:

1. **Merged via Pull Request:** No direct commits to `main`.
   * **Verify:** Check the closed Pull Request in GitHub history (`git log --merges` or the PR tab on `main`).
2. **CI/CD pipeline passes:** All automated validation and security workflows succeed on the PR branch before merge. (Starting from 11th December 2026)
   * **Verify:** Green status check on the PR's GitHub Actions run (`Checks` tab).
3. **Evidence is saved in the `evidence/` directory:** Output logs, command proofs, digests, or screenshots proving the item works are committed and indexed.
   * **Verify:** Matching file exists under `evidence/` and is linked in the `README.md` Evidence Index.
4. **Reasoning is documented:** The architectural trade-offs or operational steps behind the change are written down.
   * **Verify:** Corresponding entry exists in `docs/adr/` (for architectural decisions) or `docs/` / runbooks (for operational procedures).
5. **Zero secrets committed:** No credentials, tokens, private keys, or sensitive environment files exist in the diff or Git history.
   * **Verify:** Both the **Betterleaks** CI check and **GitHub Push Protection** pass with zero findings.
