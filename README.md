# my-portfolio-api

A single serverless function that returns the images in a Cloudinary folder, for use by a portfolio site.

## What it does

`api/getCloudinaryImages.js` calls the Cloudinary Admin API (`/resources/image`) with a folder prefix and a limit of 100, and returns the `resources` array as JSON. It responds with status 500 if the request fails or the response has an unexpected shape. The API credentials stay on the server.

## Stack

JavaScript, Axios. The `api/` layout and `(req, res)` handler follow the Vercel serverless function convention.

## Configuration

Set these environment variables in the hosting provider. Do not commit them.

| Variable | Purpose |
|---|---|
| `CLOUDINARY_CLOUD_NAME` | Cloudinary account name |
| `CLOUDINARY_API_KEY` | API key |
| `CLOUDINARY_API_SECRET` | API secret |
| `CLOUDINARY_FOLDER` | Folder prefix to list |

## How to run

Dependencies are declared in `api/package.json` (`cd api && npm install`). The repository has no run or deploy script; deploy it to a platform that serves `api/` as functions, then request `/api/getCloudinaryImages`.

## Status

Small utility from 2024, not maintained. No tests.
