# Release and Joomla Update System

The package manifest registers this feed:
`https://raw.githubusercontent.com/frydendal/FRDNDL_Mail2Article/main/update.xml`

The feed must reference the exact installer ZIP attached to a GitHub Release. For version 0.4.8 the intended asset URL is:
`https://github.com/frydendal/FRDNDL_Mail2Article/releases/download/v0.4.8/FRDNDL_Mail2Article_0.4.8.zip`

Publication sequence:
1. Commit reviewed source to `main`.
2. Run the release checklist on the exact build.
3. Tag the approved commit `v0.4.8`.
4. Publish GitHub Release `v0.4.8` and attach the installer ZIP with the exact asset name above.
5. Publish `update.xml` to `main`.
6. Open Joomla System → Update → Update Sites and confirm the FRDNDL feed is enabled.
7. Open System → Update → Extensions, clear/update cache if necessary, and verify Joomla discovers the new package.
8. Perform an actual update on a disposable test site and confirm component, task plugin, settings and scheduled task records are retained.

A manifest declaration alone does not prove that the update feed or release asset is available.
