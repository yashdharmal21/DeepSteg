# DeepSteg

**[Open the web app](https://yashdharmal21.github.io/DeepSteg/)** · [Browse the web source](docs/index.html)

Choose **Try a sample comparison** to see two versions of the same landscape. Move the divider, then select **Differences** to find the added balloon. **Heatmap** shows what changes when the original preview is recompressed as JPEG. The PDF report captures both views.

### Web edition

- JPEG, PNG and WebP files up to 15 MB and 32 megapixels, with a 16,384-pixel maximum side.
- The browser computes SHA-256 over the full file. **Remember fingerprint** stores only the hash locally. Choose **Forget fingerprint** on the same file to remove it.
- Analysis uses previews scaled to a maximum side of 1,600 pixels, with transparency composited onto white. The second preview is fitted to the first. A colour map measures the largest absolute RGB channel difference per pixel, saturating at 32. JPEG recompression uses quality 0.90.
- No image upload, external analysis service or shared registry. A downloaded report contains previews, names and hashes.
- Compression patterns alone cannot establish manipulation or identify AI-generated images.

GitHub Pages serves the static files from `main/docs`. To run locally, use `python -m http.server 8000 --directory docs` and open http://localhost:8000.

## Original Python prototype

A Flask prototype for checking whether an uploaded image matches a previously recorded file and inspecting changes introduced by JPEG compression.

**Python · Flask · MySQL · Pillow · OpenCV**

### How the Python verification endpoint works

1. The upload form sends an image to [`POST /verify`](app.py) as multipart form data under the key `image`.
2. [The analysis module](verify_image.py) computes a SHA-256 digest. The application looks for a matching `image_hash` in the MySQL `images` table.
3. The endpoint returns JSON with the digest, a database match flag and an error level analysis score.

A match means the file matches a stored record. A crop or re-export can change that result. A missing record does not establish tampering.

### Reading the Python results

| Field | Interpretation |
| --- | --- |
| `exists_in_db` | Whether a matching hash is registered |
| `ela_score` | Compression difference measured by the prototype |
| `ela_detected` | Whether the score crosses the prototype threshold |
| `deepfake_detected` | Experimental error flag. This is not a validated deepfake classifier. |

### Local setup

The Python prototype expects a local MySQL database named `deepsteg_db` with an `images` table. Set `DEEPSTEG_DB_USER` and `DEEPSTEG_DB_PASSWORD` in your shell using a dedicated development account. Keep passwords out of Git.

Run `python app.py` for the web interface. For a local test, `python verify_image.py path/to/sample.jpg` checks a sample image and writes a new hash to the development database if missing. Importing the verification module does not run the sample.

[Devfolio project and hackathon background](https://devfolio.co/projects/deepsteg-4db9)
