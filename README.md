# GrowBiz

GrowBiz is a responsive business website built with React. Visitors can explore
the services and submit a contact form. The form sends its data to a Vercel
serverless API, which validates the request and stores it in MongoDB.

> The contact form stores submissions in MongoDB. It does not send email
> notifications, and the project does not currently provide an API to list or
> retrieve saved contacts.

## Contents

- [Project structure](#project-structure)
- [Tools and technologies](#tools-and-technologies)
- [How the project works](#how-the-project-works)
- [Contact HTTP API](#contact-http-api)
- [Run locally](#run-locally)
- [Build and preview](#build-and-preview)
- [Deploy to Vercel](#deploy-to-vercel)
- [Troubleshooting](#troubleshooting)

## Project structure

```text
growbiz/
├── api/
│   └── contact.js             # POST API, validation, and MongoDB save
├── src/
│   ├── components/
│   │   ├── About.jsx          # About section
│   │   ├── Contact.jsx        # Contact form and API request
│   │   ├── Footer.jsx         # Page footer
│   │   ├── Hero.jsx           # Homepage hero section
│   │   ├── Navbar.jsx         # Site navigation
│   │   └── Services.jsx       # Services section
│   ├── App.jsx                # Composes the page sections
│   ├── index.css              # Global and responsive styles
│   └── main.jsx               # React application entry point
├── screenshots/
│   ├── growbiz-home.png
│   ├── growbiz-services.png
│   ├── growbiz-contact-redacted.png
│   └── mongodb-contacts-redacted.png
├── .env.local                 # Local secrets; ignored by Git
├── .gitignore                 # Excludes secrets and generated files
├── index.html                 # Vite HTML entry point and page metadata
├── package-lock.json          # Exact npm dependency versions
├── package.json               # Dependencies and npm scripts
├── README.md
├── vercel.json                # Vercel build configuration
└── vite.config.js             # Vite configuration
```

`node_modules/`, `dist/`, and `.vercel/` are generated locally and are not
committed to Git.

## Tools and technologies

| Tool | Purpose |
| --- | --- |
| React 18 | Builds the interactive page and contact form |
| Vite 6 | Frontend development server and production bundler |
| JavaScript and CSS | Application logic, layout, and responsive styling |
| Lucide React | Icons used in the interface |
| Node.js | Runs the development tools and Vercel function runtime |
| Vercel Functions | Runs the server-side `/api/contact` endpoint |
| Mongoose 8 | Defines the contact data model and connects to MongoDB |
| MongoDB Atlas | Stores contact form submissions |
| GitHub | Source code repository |
| Vercel | Builds and hosts the website and API |

## How the project works

1. `src/main.jsx` mounts the React application into the root element in
   `index.html`.
2. `src/App.jsx` assembles the navigation, hero, services, about, contact, and
   footer components.
3. A visitor fills out the form in `src/components/Contact.jsx`. Browser form
   validation checks required fields, email format, and maximum input lengths.
4. On submit, the component sends a JSON `POST` request to `/api/contact` and
   shows a loading state while it waits.
5. Vercel routes `/api/contact` to `api/contact.js`. The function checks the
   HTTP method, validates the submitted values, and reads `MONGODB_URI` from
   the server environment.
6. Mongoose connects to MongoDB and saves the contact. The `Contact` model has
   `name`, `email`, `subject`, `message`, and `createdAt` fields. Mongoose
   stores these records in the `contacts` collection by default.
7. The API returns a JSON result. The form displays the result and clears its
   fields only when the save succeeds.

## Contact HTTP API

### `POST /api/contact`

Submits and stores a contact. The endpoint accepts JSON with all four fields:

| Field | Type | Rules |
| --- | --- | --- |
| `name` | string | Required, non-empty, maximum 80 characters |
| `email` | string | Required, valid email format, maximum 254 characters |
| `subject` | string | Required, non-empty, maximum 150 characters |
| `message` | string | Required, non-empty, maximum 2000 characters |

Request header:

```http
Content-Type: application/json
```

Example request (replace the base URL with your Vercel deployment URL):

```sh
curl --request POST "https://<your-deployment>.vercel.app/api/contact" --header "Content-Type: application/json" --data "{\"name\":\"Alex Example\",\"email\":\"alex@example.com\",\"subject\":\"Project enquiry\",\"message\":\"I would like to learn more about your services.\"}"
```

This request creates a real database record. Use test-only details when testing.

### Responses

| HTTP status | Meaning | Example body |
| --- | --- | --- |
| `201 Created` | Contact saved successfully | `{"success":true,"message":"Contact submitted successfully"}` |
| `400 Bad Request` | Missing or invalid fields | `{"success":false,"message":"Please enter valid information"}` |
| `405 Method Not Allowed` | Request method is not `POST` | `{"success":false,"message":"Method not allowed"}` |
| `500 Internal Server Error` | MongoDB configuration, connection, or save failed | `{"success":false,"message":"Unable to submit your message. Please try again."}` |

For missing fields, the API returns `400` with `"All fields are required"`.
Only `POST /api/contact` is implemented; there are no contact-list or contact
detail endpoints.

## Run locally

### Prerequisites

- Node.js 18 or newer and npm
- A MongoDB database (MongoDB Atlas is supported)
- Access to the Vercel CLI for the serverless API runtime

### Setup

1. Install the project dependencies:

   ```sh
   npm install
   ```

2. Create or edit `.env.local` in the project root and add your MongoDB
   connection string:

   ```dotenv
   MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>/<database>
   ```

   Replace the placeholders with your real Atlas connection details. If the
   username or password contains reserved URL characters, URL-encode them.
   Never commit or share the real URI. `.env.local` is ignored by Git.

3. Sign in to Vercel CLI and link the folder to your Vercel project when
   prompted:

   ```sh
   npx vercel login
   npx vercel link
   ```

4. Start the frontend and API together:

   ```sh
   npm run dev:vercel
   ```

   Open the local URL printed by the Vercel CLI.

`npm run dev` starts Vite's frontend only; it does not run the Vercel API
function. The contact form's API request therefore needs `npm run dev:vercel`
or a deployed Vercel environment.

## Build and preview

Create a production frontend build:

```sh
npm run build
```

Preview the built frontend:

```sh
npm run preview
```

`npm run preview` serves the static frontend build; use `npm run dev:vercel`
when you also need the local serverless API.

Available npm scripts:

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start Vite frontend development server only |
| `npm run dev:vercel` | Start local Vercel development runtime (frontend and API) |
| `npm run build` | Create the production frontend build in `dist/` |
| `npm run preview` | Preview the production frontend build |

## Deploy to Vercel

1. Push the project to GitHub and import the repository in Vercel.
2. In Vercel, open **Project → Settings → Environment Variables** and add
   `MONGODB_URI` for Production and any other environments you use (such as
   Preview).
3. Ensure your MongoDB network access rules allow connections from the
   deployment environment.
4. Deploy the project. `vercel.json` sets the build command to `npm run build`
   and the static output directory to `dist`. Vercel deploys `api/contact.js`
   as a serverless function.

The local `.env.local` file is not uploaded to Vercel. The `MONGODB_URI` value
must be configured in Vercel's project settings for deployed API calls to save
contacts.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Form reports a `405` error | Submit with `POST`; use `npm run dev:vercel` locally |
| Form reports a `400` error | Provide all fields, a valid email, and stay within the documented character limits |
| Form reports a `500` error | Check `MONGODB_URI`, Atlas credentials/network access, and Vercel function logs |
| API works locally but not after deployment | Add `MONGODB_URI` to Vercel Environment Variables and redeploy |
| `vercel dev` asks to authenticate or link a project | Run `npx vercel login`, then `npx vercel link` |

## Current validation

The production frontend build has passed, and the configured MongoDB URI has
passed a read-only connectivity ping. A test contact was not written during
that check.

## Live website and screenshots

Visit the live GrowBiz website: [https://growbiz-web.vercel.app](https://growbiz-web.vercel.app).

### Homepage

![GrowBiz homepage](./screenshots/growbiz-home.png)

### Services

![GrowBiz services](./screenshots/growbiz-services.png)

### Contact form (personal entries redacted)

![GrowBiz contact form with personal entries redacted](./screenshots/growbiz-contact-redacted.png)

### MongoDB storage (contact records redacted)

![MongoDB contacts collection with record contents redacted](./screenshots/mongodb-contacts-redacted.png)
