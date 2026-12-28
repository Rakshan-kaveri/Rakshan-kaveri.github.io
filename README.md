# Rakshan Kumar — Personal Profile

Portfolio site for Rakshan Kumar, a 3rd-year B.Tech Information Technology student at MIT Manipal, featuring [Private Share](https://github.com/Rakshan-kaveri/private-share), [SkyCast](https://github.com/Rakshan-kaveri/weather), [TakeNote](https://github.com/Rakshan-kaveri/takenote-app), [ChatBinder](https://github.com/Rakshan-kaveri/ChatBinder), [ChatShift](https://github.com/Rakshan-kaveri/chatshift), [AquaTank](https://github.com/Rakshan-kaveri/AquaTank) and [VoiceBit](https://github.com/Rakshan-kaveri/VoiceBit).

## Tech
- HTML
- CSS
- JavaScript

## Local development
From the project folder, open `index.html` in a browser or run a small local static server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## GitHub Pages deployment
This project is prepared for GitHub Pages hosting.

1. Push the repository to GitHub.
2. In GitHub, open the repository.
3. Go to Settings → Pages.
4. Set Source to `Deploy from a branch`.
5. Set Branch to `main` and Folder to `/`.
6. Save.

Live URL:
https://rakzu.xyz/ (also www.rakzu.xyz, portfolio.rakzu.xyz and Rakshan-kaveri.github.io, which redirect to it)

The custom domain is set in Settings → Pages and stored in the `CNAME` file. DNS is on Cloudflare: `rakzu.xyz` and `www` are DNS-only CNAMEs to `rakshan-kaveri.github.io`; `portfolio` is a proxied record with a Cloudflare redirect rule to `rakzu.xyz`.

## Replace the profile photo
Place the real profile image at:

`assets/profile.jpeg`

The page includes a graceful placeholder if the image is missing.
