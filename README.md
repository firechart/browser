# FireChart Browser Lite

FireChart Browser reads FHIR® the way a person reads it: a patient as a page with the problems, the medications and the visits, a profile
as a tree of its elements, a search as a form. Browser Lite is its free edition, a web application you run on your own host or install from
the browser. It works on Windows, macOS, Linux, iOS and Android, on a desktop, a tablet and a phone.

- Website: [firechart.org](https://firechart.org)
- Try it without installing anything: [lite.firechart.org](https://lite.firechart.org)
- Documentation: [firechart.org/docs](https://firechart.org/docs/)

This repository holds no source code. It holds this README, the files to start Lite with Docker Compose
([`docker-compose.yml`](docker-compose.yml), [`config/installation.json`](config/installation.json) with every option, and
[`nginx/tls.conf`](nginx/tls.conf) for https without a reverse proxy), the Docker image
`ghcr.io/firechart/browser-lite` and the [issues](https://github.com/firechart/browser/issues).

## Features

**Clinical Browser.** Point it at a FHIR® server and browse what it holds:

- the resource types of the server and their lists, with FHIR® Search in the address, so a search can be bookmarked and shared;
- search forms made for each type of record: designed by hand for patients and encounters, built from the FHIR® specification for every other
  type, with the codes to choose from taken from your server;
- the page of every record, as a readable view or as its source, with its references one click away;
- the **patient summary** in the sections of the HL7® International Patient Summary (problems, medications, allergies, immunizations,
  procedures, results and vital signs with their trends) and the **encounter summary**, each on one page;
- a query of your own to the server, its answer as cards, as source or as the graph of a Bundle.

**Conformance Browser.** The core specification of FHIR® STU3, R4, R4B and R5 and US Core ship with the application. Profiles, extensions,
value sets and search parameters open with their element trees, cross references and source, and a search finds any of them by name.

**Also:**

- FHIR® STU3, R4, R4B and R5.
- The records go from your FHIR® server straight to the browser. The application sends no telemetry, and its log stays on the device.
- Several FHIR® servers side by side. Your bookmarks and recent pages are kept on the device.
- Once installed, it starts without a network connection.
- Several languages and a right-to-left layout. The pages pass the automated WCAG 2.2 AA checks of axe and work from the keyboard.

## Limitations of Lite

- **Open FHIR® servers only.** Lite sends no credentials: no Basic authentication, no token, no OAuth2, no SMART on FHIR®, no launch from an EHR.
- **Packages.** The five packages that ship with the image. With the package service of FireChart turned on (`OfflinePackages`, below) a user
  adds up to five more packages of the FHIR® registry.
- **The look is FireChart's.** No logo of your organization and no FHIR® themes of your own (cards, summaries and search forms).
- **No embedding.** Lite cannot be shown in a frame of another site and has no JavaScript SDK.
- **No print.** Printing a patient summary and saving it as an IPS document are of Browser Enterprise.
- **No server of its own.** Lite has no users, roles, sign-in or audit trail. Your FHIR® server decides what a user may read.

## Installation with Docker

The image is static files served by nginx on port 8080: no database, no sign-in to the registry.

**Quick start.** Clone this repository and start it:

```sh
git clone https://github.com/firechart/browser.git firechart-lite
cd firechart-lite
docker compose up -d
```

Open `http://localhost:8082`. Lite starts with two public test FHIR® servers, SMART Health IT and HAPI FHIR, from
[`config/installation.json`](config/installation.json), and with the Conformance Browser. Put the address of your own FHIR® server in that
file (see [Configuration](#configuration)) and reload the page. The options you may turn on are there in comments. Update:
`docker compose pull`, then `docker compose up -d`.

The compose file publishes the port on `127.0.0.1` only, so Lite opens on the computer that runs it. For the other people of your network,
give it https and a host name (below): an address such as `http://192.168.1.10:8082` is not a secure context, and the browser keeps no data
of the application there.

**Without the repository**, one container:

```sh
docker run -d --name firechart-lite -p 8082:8080 --restart unless-stopped ghcr.io/firechart/browser-lite:latest
```

Open `http://localhost:8082`. This publishes the port on every interface of the host; add `127.0.0.1:` before `8082` to keep it local, as
the compose file does. With a configuration file (below) in `./config/installation.json`:

```sh
docker run -d --name firechart-lite -p 8082:8080 --restart unless-stopped \
  -v "$PWD/config:/usr/share/nginx/lite/config:ro" \
  ghcr.io/firechart/browser-lite:latest
```

**Use https and a host name of its own** (`lite.example.org`). The browser keeps the data of the application (servers, bookmarks, packages)
and its offline copy by the host, and only in a secure context: https, or `http://localhost`. Choose the host before your users install the
application: their installations and data stay with it. Put a reverse proxy with a certificate (nginx, Caddy, Traefik, a tunnel) in front of
the container.

**TLS in the container itself**, where no reverse proxy stands in front. The repository has it ready, turned off:

1. Put the certificate in `ssl/`: `cert.crt`, the certificate in PEM followed by the intermediate certificates of its chain, and
   `cert.key`, its private key (`.gitignore` keeps them out of git).
2. In [`nginx/tls.conf`](nginx/tls.conf) remove the `#` at the start of every line of the two `server` blocks: https on 443, and http on 80
   that sends every address to https.
3. In [`docker-compose.yml`](docker-compose.yml) remove the `#` before the lines marked `TLS`, then `docker compose up -d`.

nginx of the image reads every file of `/etc/nginx/conf.d`, and `tls.conf` is mounted beside the one of the image, which keeps serving the
application on 8080. Never name it `default.conf`: that replaces the configuration of the image, and nothing listens on 8080. After a new
certificate restart the container (`docker compose restart`). The browsers of the users must trust the certificate: with one they do not
trust the application is not installed and keeps no data on the device.

The container answers `GET /health` with `Healthy`. Every answer is revalidated (`Cache-Control: no-cache` with an ETag), so a new version
reaches the users at their next start.

**A FHIR® server on http.** A page on https cannot read a server on plain http. To reach one, run Lite on `http://localhost` of your own
computer, or put the server behind https. Every FHIR® server must allow the origin of Lite in its CORS.

## Configuration

One optional file, `installation.json`, in the folder mounted at `/usr/share/nginx/lite/config`. It is read at every start of the application,
so a change reaches every device the next time it opens Lite. Comments (`//` and `/* */`) and a comma after the last item are allowed, as in
`appsettings.json` of .NET. Without the file Lite starts with no FHIR® server and without the Conformance
Browser.

```json
{
  "FireChart": {
    "Servers": [
      {
        "Name": "My FHIR server",
        "BaseUrl": "https://fhir.example.org/fhir"
      },
      {
        "Uid": "890a1b03-7f63-4766-bbfe-e85fea378511",
        "Name": "HAPI FHIR",
        "BaseUrl": "https://hapi.fhir.org/baseR4",
        "PageSize": 50,
        "TimeoutSeconds": 30
      }
    ],
    "AllowUserServers": true,
    "ConformanceBrowser": true,
    "OfflinePackages": "https://app.firechart.org/api/offline-packages/"
  }
}
```

| Parameter | Default | Meaning |
|---|---|---|
| `Servers` | none | The FHIR® servers of your organization. Users see them marked *Organization* and cannot change or delete them. |
| `AllowUserServers` | `false` | `true`: users add FHIR® servers of their own, kept on their device, beside those of the file. `false`: the servers of the file only. |
| `ConformanceBrowser` | `false` | `true`: the menu *Packages* and the Conformance Browser. `false`: no menu, the pages are not found. |
| `LogRequests` | `false` | `true`: the console of the browser shows each request to a FHIR® server in full. `false`: its type and the names of its search parameters only. |
| `OfflinePackages` | none | The package service of FireChart, `https://app.firechart.org/api/offline-packages/`: users add packages of the FHIR® registry beyond the five that ship with the image (up to five). None: the five packages only. Needs `ConformanceBrowser`. |

A server of `Servers`:

| Field | Default | Meaning |
|---|---|---|
| `Name` | required | The name shown in the application, at least 3 characters. |
| `BaseUrl` | required | The base address of the FHIR® server, `https://...`. |
| `CorsProxy` | none | The address of this server at a CORS proxy you run, `https://fhir-proxy.example.org/ehr`, for a server that does not let a browser read it. The requests go through the proxy, `BaseUrl` stays the address of the server itself. See [our CORS proxy for FHIR® servers](https://github.com/firechart/fhir-cors-proxy). |
| `Uid` | a key from `BaseUrl` | A GUID that names the server in the addresses of its pages, bookmarks and recent pages. Give one to keep them when the address of the server changes. |
| `FhirRelease` | from `/metadata` | `STU3`, `R4`, `R4B` or `R5`, for a server whose `/metadata` cannot be read. |
| `PageSize` | `100` | The number of records on a page of a list (`_count`). |
| `TimeoutSeconds` | `60` | How long one request may take, in seconds. |
| `MaxGetUrlLength` | `2000` | The longest search sent as GET, in characters. A longer one goes as `POST _search`. |
| `Decimals` | `2` | The most decimal places of a value (up to 10). A value with more is rounded. |

A file that is not valid JSON stops the application at its start, and the console of the browser names the line of the mistake.

## FireChart Browser Enterprise

In development, with a public demo at [enterprise.firechart.org](https://enterprise.firechart.org) over our test FHIR® server.
Everything of Lite, and:

- **Every way of access**: Basic authentication, a token, OAuth2 and SMART on FHIR®, for protected FHIR® servers too.
- **Launch from your EHR**: open a patient in the Browser right from your EHR with the SMART on FHIR® EHR launch.
- **The FHIR® servers of your organization**, set up once by an administrator and ready for every user.
- **Any FHIR® packages**: the Conformance Browser with any package of the registry and the implementation guides of your organization.
- **Your logo and your FHIR® themes**: your own cards, summaries and search forms, made in the FireChart Designer.
- **Inside your own application**: the Clinical Browser and the Bundle Visualizer in your product or portal, in a frame or with the
  JavaScript SDK.
- **The patient summary on paper and as an IPS document**: printed with the sections you choose, and saved as a FHIR® document in the
  form of the HL7® International Patient Summary.

News of it will be on [firechart.org](https://firechart.org).

## Feedback and bugs

Report bugs and suggest features in the [issues](https://github.com/firechart/browser/issues). Say which version you run (*About* in the
menu), the browser and the device, and the address of the page.

**Never put a real patient's data in an issue**: no names, identifiers, screenshots or FHIR® resources of real people. Use synthetic data,
the test patients of a public FHIR® server or [Synthea](https://synthetichealth.github.io/synthea/).

## License

FireChart Browser Lite is free to use under the [FireChart Software License](https://firechart.org/legal/license). FHIR® and HL7® are
registered trademarks of Health Level Seven International (HL7). Their use does not constitute endorsement by HL7.
