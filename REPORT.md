# Report, lab 28

**Name: Sobar Danil**
**Group: PO 25-Z**

## PR

- My `profile` PR: https://github.com/Danil-ai-sys/kilc-po25-z-backend-lab28-Danil-ai-sys/pull/1

## Requests in /docs

Log in with the Authorize button. Do the requests in this order and write the status code of each.

| # | Request | Status |
|---|---|---|
| 1 | `PATCH /users/me` with `{"bio": "Hello"}` | 200 |
| 2 | `PATCH /users/me` with `{"role": "admin"}` | 422 |
| 3 | `POST /users/me/avatar` with a photo under 1 MB | 200 |
| 4 | `POST /users/me/avatar` with a PDF or a `.txt` file | 415 |
| 5 | `POST /users/me/avatar` with a photo over 1 MB | 413 |
| 6 | `GET` the `avatar_url` from line 3, without a token (Bruno, Auth: No Auth) | 401 |
| 7 | `POST /users/me/password` with a wrong `old_password` | 403 |
| 8 | `POST /users/me/password` with the right `old_password` | 204 |

## Files

What is the name of your photo on your computer, and what is its name in `uploads/avatars/`?

On my computer: `Снимок экрана 2026-04-21 212200.png`. In `uploads/avatars/`: `795cf99bb21841459587540d8ce72cce.png`.

Rename a `.txt` file to `photo.png` and upload it. What status do you get, and why? One sentence.

415: the server checks the first bytes of the file, not its name or `content_type`, and a text file does not start like a PNG or JPEG.

## Password

After line 8, what happens to the refresh token you got before it? Why is that good? One sentence.

It stops working (401), because its row is deleted, so anyone who logged in with the old password cannot get new tokens.
