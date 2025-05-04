**Table of Contents**

- [Live demo site](#live-demo-site)
- [Try BAT locally with Docker](#try-bat-locally-with-docker)
- [Privacy Policy](#privacy-policy)

## Live demo site

See BAT in action at [https://demo-bat.gpvcloud.com/](https://demo-bat.gpvcloud.com/) (built from the `dev` branch).

## Try BAT locally with Docker

You can also try BAT on your local machine with Docker (linux/amd64 and linux/arm64):

```sh
$ docker run -p 8080:8080 --name bat-demo btnguyen2k/bat
```

or with Docker on Windows (windows/amd64):

```powershell
PS> docker run -p 8080:8080 --name bat-demo btnguyen2k/bat-windows:win
```

Then open your browser and navigate to [http://localhost:8080/](http://localhost:8080/)

![BAT Landing page](./images/bat-demo-landing.png "Landing page")

![BAT Dashboard](./images/bat-demo-dashboard.png "Dashboard")

## Privacy Policy

The Blazor Admin Template (BAT) demo site and the Docker instance do not collect any personal information about you. However, the site and the Docker instance may use cookies to track login sessions and other user interactions. The site and the Docker instance do not use cookies or other tracking technologies to gather data directly from your visit.

**Login using thrird-party services**

The BAT demo site and the Docker instance allows you to log in using third-party services (e.g. Microsoft, LinkedIn, GitHub, etc). When you log in using a third-party service, the site will redirect you to the third-party service's login page. After you log in successfully, the third-party service will redirect you back to the BAT demo site with an access token. The site/Docker instance will use this access token to authenticate you and retrieve your public profile information from the third-party service.

The third-party service may use cookies and other tracking technologies according to their privacy policy.

**Third-Party links**

The BAT demo site and the Docker instance may contain links to third-party websites or services. Once you click on a third-party link, you will be directed to that website. The site/Docker instance have no control over the content, privacy policies, or practices of these third-party websites and encourage you to review their privacy statements.

**Changes to this Privacy Policy**

The BAT's developer team may update this Privacy Policy from time to time. Any changes will be posted on this page with the updated date.

**Contact us**

If you have any questions, concerns, or requests regarding this Privacy Policy, please reaching to BAT's developer team via project's [GitHub repository](https://github.com/DDTH/blazor-admin-template).

By visiting the BAT demo site or launching the Docker instance, you agree to the terms of this Privacy Policy.

Last updated: 2024-12-02
