[Yogafire](https://github.com/mozilla/yogafire) is the true packaged-app version of the Firefox Marketplace (not the Yulelog, the `<iframe>`'d version).

Commands for creating, submitting, and approving a new version of the package:

For Dev:
```bash
make package_dev
```

For Stage:
```bash
make package_stage
```

For Production:
```bash
make package_prod
```

# Create new package
```bash
make package_prod
```

# Upload new version
1. `make submit_package_prod`
2. This will open https://marketplace.firefox.com/developers/app/marketplace-package/status#upload-new-version
3. Click "Select a file…" button.
4. Upload `Marketplace_prod_20140421132443.zip`
5. Make sure that "Multiple Network Information" and "Network Information" minimum requirements are selected.
6. Click "Save Changes" button.

# Approve new version
1. Make sure you are not listed as one of the owners (so you can approve the app yourself). Open https://marketplace.firefox.com/developers/app/marketplace-package/ownership is where you can change the team owners.
2. `make approve`
3. This will load https://marketplace.firefox.com/reviewers/apps/review/marketplace-package#review-actions 
4. Click "Push to public" button.
5. In comments enter a short message (e.g., "OK").

# Update preloaded Marketplace in Firefox OS' Gaia
1. Check out mozilla-b2g/gaia
2. Check out a new branch
3. `curl 'https://marketplace.firefox.com/marketplace-package.webapp'`
4. Copy the `package_path` (e.g., `https://marketplace.firefox.com/downloads/file/251994/marketplace-20140331214114.zip`)
5. `cd apps/marketplace.firefox.com`
6. `rm application.zip`
7. `curl 'https://marketplace.firefox.com/downloads/file/251994/marketplace-20140331214114.zip' > application.zip`
8. `curl 'https://marketplace.firefox.com/marketplace-package.webapp' -I`
9. Copy the manifest's `ETag` header (e.g., `"a10ca98addc3785e92ead363281c425bd7114b84a4162f50096593b76a7ac2c3"`)
10. `curl 'https://marketplace.firefox.com/downloads/file/251994/marketplace-20140331214114.zip'`
11. Copy the package's `ETag` header (e.g., `"bf5f4736daffaf7982c872efc4beb38f440d5d84a6fb3f82c5d434cca6abd4d5"`)
12. Edit `metadata.json` such that the `etag` field matches the ETag for the manifest and the `packageEtag` field matches the ETag for the package, like so:
  ```diff
  + "etag": "\"a10ca98addc3785e92ead363281c425bd7114b84a4162f50096593b76a7ac2c3\"",
  + "packageEtag": "\"bf5f4736daffaf7982c872efc4beb38f440d5d84a6fb3f82c5d434cca6abd4d5\"",
  ```
(The escaped quotation marks are not typos. That's how it should be.)

13. Add your changes and make the commit message something like `Bug 989470 - Fix MCC/MNC dual SIM detection in Marketplace app`
14. Go to the bug and create a new attachment (à la https://bugzilla.mozilla.org/attachment.cgi?bugid=989470&action=enter)
15. Click the "paste text as attachment"
16. For the "File" field, paste the link to the pull request (e.g., `https://github.com/mozilla-b2g/gaia/pull/17839`)
17. For the "Description" field, paste the PR name (e.g., `Fix MCC/MNC dual SIM detection in Marketplace app`)
18. Under "Flags:", request `review` `?` `:julienw` (or `:fabrice` or someone else on the Gaia team)
19. You're done!
