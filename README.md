# DeepSteg

A Flask prototype for checking whether an uploaded image matches a previously recorded file and inspecting changes introduced by JPEG compression.

**Python · Flask · MySQL · Pillow · OpenCV**

## How verification works

1. The upload form sends an image to [`POST /verify`](app.py) as multipart form data under the key `image`.
2. [The analysis module](verify_image.py) computes a SHA-256 digest. The application looks for a matching `image_hash` in the MySQL `images` table.
3. The endpoint returns JSON with the digest, a database match flag and an error level analysis score.

A match means the file matches a stored record. A crop or re-export can change that result. A missing record does not establish tampering.

## Reading the results

| Field | Interpretation |
| --- | --- |
| `exists_in_db` | Whether a matching hash is registered |
| `ela_score` | Compression difference measured by the prototype |
| `ela_detected` | Whether the score crosses the prototype threshold |
| `deepfake_detected` | Experimental error flag. This is not a validated deepfake classifier. |

## Project status

This repository contains the local verification prototype. It expects a local MySQL database named `deepsteg_db` with an `images` table. Set `DEEPSTEG_DB_USER` and `DEEPSTEG_DB_PASSWORD` in your shell using a dedicated development account. Keep passwords out of Git.

Run `python app.py` for the web interface. For a local test, `python verify_image.py path/to/sample.jpg` checks a sample image and writes a new hash to the development database if missing. Importing the verification module does not run the sample.

[Devfolio project and hackathon background](https://devfolio.co/projects/deepsteg-4db9)
