# Overview

The frontend of StuyActivities is hosted on **Netlify**. The backend is hosted on our own server, provided by **Digital Ocean**, running **CapRover**. That server also hosts the database (**MySQL**) and various other bits and bobs.

# Table

This is copied from stuyactivities-credentials/services.md. If you have access to that file and view it, you will be able to see the credentials for some of these services:

| Service        | Use                                                     |
|----------------|---------------------------------------------------------|
| Digital Ocean  | Server host                                             |
| Caprover       | Orchestrate Docker containers + Resource dashboard      |
| MySQL          | Database                                                |
| Cloudinary     | Image host                                              |
| Cloudflare     | Domain name management                                  |
| Google Domains | Domain name registar                                    |
| Sendgrid       | Emails                                                  |
| Honeybadger    | Error alerts                                            |
| Icons8         | Icons                                                   |
| LetsEncrypt    | HTTPS Certificates                                      |
| Heroku         | Frontend Host                                           |
| Netlify        | PR preview deploys + Freshman Caucus site               |
| GitHub Actions | PR testing (backend)                                    |
| Coveralls      | Testing                                                 |
| Restyled       | Github bot for Prettier linter                          |
| Dependabot     | Auto creates PRs for library updates                    |
| Mergify        | Auto merges PRs from dependabot                         |
| Nginx          | Reverse Proxy (Built into CapRover)                     |
| Poste-IO       | Mail Server                                             |

# Using CapRover

# Debugging a Crash
