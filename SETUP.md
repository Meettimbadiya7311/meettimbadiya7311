# Setup your GitHub profile repository

1. Create or open the public repository named **`meettimbadiya7311`**. The repository name must exactly match your GitHub username for it to appear as your profile README.
2. Upload the **contents** of this folder to the repository root. Do not upload the enclosing folder as a nested directory.
3. In GitHub, open **Settings → Actions → General → Workflow permissions** and ensure workflows can read and write repository contents.
4. Open **Actions → Update GitHub profile activity → Run workflow** once to test it.
5. The workflow refreshes the contribution snake and banner daily. It reads the public GitHub contribution calendar, so no personal access token or secret is required.

## Notes

- Daily schedule: `00:17 UTC` (05:47 India Standard Time).
- GitHub may delay scheduled workflows during high load.
- The graph reflects public GitHub contribution-calendar data. Private contributions may not appear.
- The workflow commits generated SVG changes to `main`. Change the branch in `.github/workflows/profile-activity.yml` if your default branch differs.
- Review project names, statuses, and technologies before publishing.
