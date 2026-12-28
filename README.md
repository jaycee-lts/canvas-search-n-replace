[# Canvas Export Search](https://jaycee-lts.github.io/canvas-search-n-replace/)

A static browser tool for searching Canvas `.imscc` and `.zip` exports, with phrase replacement and a download of the updated archive.

## Run locally

1. Extract the ZIP file.
2. Keep `index.html` and `jszip.bundle.js` together in the same folder.
3. Open `index.html` in a modern browser.
4. Choose a Canvas export, enter one search phrase per line, and optionally enter one replacement per phrase in the same order.
5. Search. Replaceable content matches start selected; URL targets are marked **URL kept** and cannot be selected while **Skip URLs and link destinations** is checked. Uncheck any other matches you want to leave unchanged. Use **Group by → Module** to select or clear all replaceable matches in a module at once, or use the selection controls above the results.
6. Choose **Prepare replaced export**. Review or edit each old-to-new phrase in the confirmation dialog, then choose **Confirm and prepare export**.
7. Click the download link that appears.

The original archive is left unchanged. The export is processed in the visitor's browser; it is not sent to the hosting server.

## Publish with GitHub Pages

1. Create a GitHub repository and upload the extracted package contents to the repository root. Upload the files, not the ZIP itself.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and `/(root)`, then save.
4. After GitHub publishes the site, use the URL shown in the Pages settings.

GitHub's publishing-source instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Publish with Amazon S3

1. Extract the package and upload all files to the root of an S3 bucket.
2. In the bucket's **Properties**, enable **Static website hosting** and set the index document to `index.html`.
3. Configure read access for the intended audience, then use the bucket's website endpoint.

AWS's S3 static website guide: https://docs.aws.amazon.com/AmazonS3/latest/userguide/HostingWebsiteOnS3Setup.html

## Sharing and privacy

A publicly hosted site lets visitors access the page and its source. Do not upload course export files to the repository or bucket. Visitors select their own export after opening the page; searching and replacement happen locally in their browser.

The package includes JSZip locally, so it does not need a separate companion folder or a CDN connection. See `LICENSES/` for the bundled JSZip and pako licenses.
