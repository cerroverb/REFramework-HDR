This fork publishes REFramework nightlies with an HDR-aware ImGui menu. The change is offered upstream as praydog/REFramework#1879. Once that is merged, these builds can be retired.

The HDR changes live on the branch hdr-patches (hdr-imgui-overlay plus fork-only fixes). The job .github/workflows/hdr-nightly.yml ("HDR Nightly" in the Actions tab) checks praydog/REFramework-nightly every hour. For a new nightly it rebases hdr-patches onto it as the branch hdr-nightly, builds dinput8.dll on a Windows runner (hdr-build.yml) and publishes RE.framework.HDR.zip as a prerelease. Run it by hand with force on to rebuild an existing release.

Secrets it needs.

- HDR_PUSH_TOKEN, a personal token with the workflow scope that pushes hdr-nightly. Without it the job's own token is used, which GitHub refuses when upstream changed a file in .github/workflows.

Rebasing by hand. When the rebase fails, clone this repository, check out hdr-patches, fetch the newest praydog/REFramework nightly commit, run `git rebase <that commit>`, resolve the conflicts so the HDR changes keep working with upstream's code, and push hdr-patches (force with lease, since it is rebased). Then start the workflow again. Fixes made only on hdr-nightly are lost at the next run, so they always go to hdr-patches.

The optional secret CLAUDE_CODE_OAUTH_TOKEN lets the job try that merge, and one repair of a failed build, automatically with Claude Code. It is not needed. Without it the run simply fails on a conflict and waits for the merge by hand described above.

Switching the job off. `gh workflow disable hdr-nightly.yml -R cerroverb/REFramework-HDR` stops it, and `gh workflow enable` starts it again. Delete the secrets with `gh secret delete NAME -R cerroverb/REFramework-HDR` if the job is retired for good.

Maintainers wanted. If you would like to take this fork over, open an issue here.
