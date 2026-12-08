# NasaImageLibrary

A search app for NASA's image archive with a carousel viewer.

## Overview

NasaImageLibrary searches the NASA Images API by keyword and a date range from 1920 to 2025 and shows the matching images in a carousel, with a title, description and creation date for each.

## Features

- Keyword and date range search of NASA's image archive
- Carousel navigation with left and right buttons
- Detail view with title, description and creation date
- Clear messages for invalid input and failed requests

## Tech Stack

- **Language:** TypeScript
- **Framework:** React, React Router
- **Tools:** Vite, Axios, NASA Images API, CSS

## Architecture

A Vite single-page app. `LandingPage` collects the search, `DisplayPage` fetches results and renders the carousel, and `GalleryCard` shows each image.

## Getting Started

### Prerequisites

- Node.js and npm

### Installation

```sh
git clone https://github.com/aprameyak/NasaImageLibrary.git
cd NasaImageLibrary
npm install
```

### Usage

```sh
npm run dev
```

## License

MIT. See [LICENSE](LICENSE).
