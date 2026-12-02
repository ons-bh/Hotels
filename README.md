# Hotels Booking

A hotel booking web application built with **Next.js (Pages Router)**, **React**, **MongoDB** and **Mongoose**. It exposes a REST API for managing hotels and orders, and a server-rendered page that lists the available hotels.

## Features

- Server-side rendered hotel listing
- REST API for Hotels (list, create, delete)
- REST API for Orders (list, create, read, update)
- MongoDB persistence via Mongoose models
- MongoDB connection caching for Next.js API routes (avoids connection leaks during hot reload)
- Responsive navigation bar built with Material UI (MUI)

## Tech Stack

| Layer      | Technology                                   |
| ---------- | -------------------------------------------- |
| Framework  | Next.js 13 (Pages Router)                    |
| UI         | React 18, Material UI (`@mui/material`, `@mui/icons-material`) |
| Database   | MongoDB Atlas + Mongoose 7                   |
| HTTP       | Axios                                        |
| Runtime    | Node.js                                      |

## Project Structure

```
Hotels-main/
├── components/
│   ├── HotelList.js       # Hotel list UI + delete handler
│   ├── Navbar.js          # MUI top navigation bar
│   └── layout.js          # Root layout (App Router style, see notes)
├── models/
│   ├── Hotel.js           # Mongoose Hotel schema
│   └── Order.js           # Mongoose Order schema
├── pages/
│   ├── api/
│   │   ├── hotels/
│   │   │   ├── index.js   # GET / POST / DELETE all hotels
│   │   │   └── [id].js    # GET / POST / DELETE a hotel
│   │   └── orders/
│   │       ├── index.js   # GET / POST orders
│   │       └── [id].js    # GET / PUT / DELETE an order
│   └── index.js           # Home page (lists hotels via SSR)
├── util/
│   └── mongo.js           # Cached MongoDB connection helper
├── public/                # Static assets
├── jsconfig.json          # Path alias config
├── next.config.js         # Next.js config
├── package.json
└── .env                   # Environment variables (NOT committed - see below)
```

## API Reference

Base URL: `http://localhost:3000`
