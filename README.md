# Media Watch List

A clean Angular application for keeping track of movies and TV series you want to watch.

![Angular](https://img.shields.io/badge/Angular-22-red?logo=angular)
![TypeScript](https://img.shields.io/badge/TypeScript-6-blue?logo=typescript)
![License](https://img.shields.io/badge/license-MIT-green)

## Features

- Browse your complete media watch list
- Filter items by movies or series
- Add new media with a title, category, and release year
- Remove items from the list
- Group items by category
- Form validation for names and release years
- Lazy-loaded add-media route

## Tech Stack

- Angular 22
- TypeScript
- RxJS
- Reactive Forms
- Angular Router
- Angular HttpClient

## Getting Started

### Prerequisites

- Node.js and npm
- Angular CLI
- A compatible media API running at `http://localhost:9091`

Install Angular CLI globally if needed:

```bash
npm install -g @angular/cli
```

### Installation

```bash
git clone https://github.com/shilpihjp12/Media_Angular.git
cd Media_Angular
npm install
```

### Run the Application

```bash
npm start
```

The app will be available at [http://localhost:5000](http://localhost:5000).

You can also use the Angular CLI directly:

```bash
ng serve --port 5000
```

## API Configuration

The frontend expects a REST API at `http://localhost:9091`. API calls are defined in `src/service/media-item.service.ts`.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/media/getmedia` | Retrieve all media items |
| `GET` | `/media/getmediaByMedium?medium=<medium>` | Filter by medium |
| `GET` | `/media/getCategory` | Retrieve categories |
| `GET` | `/media/getMedium` | Retrieve available media types |
| `POST` | `/media/savemedia` | Add a media item |
| `DELETE` | `/media/deletemediabyid?id=<id>` | Remove a media item |

Start the backend API on port `9091` before loading the watch list.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm start` | Start the development server on port 5000 |
| `npm run build` | Build the application |
| `npm run lint` | Run TSLint |
| `ng serve --port 5000` | Start with Angular CLI |

## Project Structure

```text
src/
├── app/
│   ├── app.component.*       # Application shell and navigation
│   ├── app.module.ts         # Root module
│   └── app.route.ts          # Application routes
├── components/
│   ├── media-item/           # Individual media card
│   ├── media-item-form/      # Add-media form
│   └── media-item-list/      # Filtered media list
├── directive/                # Custom favorite directive
├── pipes/                    # Category grouping pipe
├── service/                  # REST API service
└── assets/                   # Images and icons
```

## Routes

| Route | Description |
| --- | --- |
| `/all` | Show all media |
| `/Movies` | Show movies |
| `/Series` | Show series |
| `/add` | Open the add-media form |

## Build

Create a production build in `dist/Media`:

```bash
npm run build
```

## License

MIT
