# FilmVault

A movie browsing app built with Next.js, React and TypeScript. It uses live data from [The Movie Database (TMDB)](https://www.themoviedb.org/), Google sign-in, and a PostgreSQL database for saved favorites.

## Features

- Browse popular and top-rated movies, with a "Load More" button
- Filter by release year and minimum rating
- Search for a movie by title
- Movie page with details, cast, trailer and similar movies
- Sign in with Google and save movies to a favorites page
- Light and dark mode, and a responsive layout

## Technology

| Part | Tools |
| --- | --- |
| Front end | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS |
| Back end | Next.js API routes |
| Sign-in | NextAuth with Google |
| Database | PostgreSQL with Prisma |
| Movie data | TMDB API |

## Run it locally

You need Node.js, a PostgreSQL database, a TMDB API key and a Google OAuth client.

1. Install the packages:

   ```bash
   npm install
   ```

2. Create a `.env` file in the project folder:

   ```bash
   DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/filmvault"
   NEXT_PUBLIC_TMDB_API_KEY="your TMDB key"
   TMDB_API_KEY="your TMDB key"
   GOOGLE_CLIENT_ID="your Google client ID"
   GOOGLE_CLIENT_SECRET="your Google client secret"
   NEXTAUTH_URL="http://localhost:3000"
   NEXTAUTH_SECRET="a long random string"
   ```

   In the Google client settings, add `http://localhost:3000/api/auth/callback/google` as an authorized redirect URI.

3. Create the database tables and start the app:

   ```bash
   npx prisma generate
   npx prisma db push
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000).

## Project structure

```
prisma/schema.prisma      Database tables
src/app/page.tsx          Home page
src/app/movie/[id]/       Movie page
src/app/search/           Search results
src/app/favorite/         Favorites page
src/app/api/              Sign-in and favorites API
src/app/components/       Shared components
src/lib/                  Database and sign-in setup
```

## Known limitations

- Favorites can be added but not removed yet.
- The heart on a movie card does not stay filled after a page reload, although the movie is saved.
- There are no automated tests yet.

---

This product uses the TMDB API but is not endorsed or certified by TMDB.
