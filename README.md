# IMDB Clone 🎬

A sleek, fully responsive IMDB-inspired movie platform built with **React**, **Vite**, **Tailwind CSS**, and **TMDB API**. Users can explore trending and popular movies, filter by genre, manage a personalized watchlist, and get genre-based movie recommendations.


## 🚀 Features

- 🏠 **Home Page**: Displays trending and popular movies with pagination.
- ⭐ **Watchlist**: Add or remove movies from your personal list, with persistent local storage support.
- 🎯 **Recommendations**: Curated top-rated movies by genre.
- 🔍 **Search & Filter**: Filter watchlist by title and genre.
- 💡 **Responsive Design**: Optimized for mobile, tablet, and desktop.
- 💾 **Local Storage**: Watchlist is stored in the browser.

## 🧰 Built With

- [React](https://reactjs.org/)
- [Vite](https://vitejs.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [React Router](https://reactrouter.com/)
- [Axios](https://axios-http.com/)
- [TMDB API](https://www.themoviedb.org/documentation/api)

## 📸 Screenshots

> 📌 You can include screenshots of the homepage, watchlist, and recommendations page here.

## ⚙️ Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/AbhiGandhi02/IMDB-Clone.git
cd IMDB-clone
```

2. Install Dependencies

```bash
npm install
```

3. Setup TMDB API Key
Create a .env file in the root directory and add your TMDB API key:
```bash
VITE_TMDB_API_KEY=your_tmdb_api_key_here
```

5. Start Development Server
```bash
npm run dev
```
Open http://localhost:5173 in your browser.

📁 Folder Structure
```bash
src/
│
├── assets/             # Static assets (logos)
├── components/         # Reusable UI components
├── context/            # React Context for watchlist state
├── utilities/          # Genre mapping data
├── App.jsx             # Main application file
├── main.jsx            # Entry point
```
