# Darija comment transliterator

A desktop app that collects comments from YouTube videos and Hespress articles and converts Darija (Moroccan Arabic) written in Latin letters and digits, such as "3" for ع and "9" for ق, into Arabic script.

**Stack:** Java · JavaFX · MySQL · YouTube Data API v3 · jsoup

## Features

- Paste a YouTube or Hespress link to fetch its comments, or type text directly
- See the author, original comment and transliteration side by side
- Save comments to MySQL
- Compare the number of comments from each source in a chart
- User accounts

Transliteration works character by character from the table in [`Mapper.java`](src/main/java/com/example/demo/Mapper.java), so it doesn't yet handle letter pairs such as "ch" or "gh".

## Run it

1. Create a MySQL database named `project`:

```sql
CREATE TABLE users (username VARCHAR(100), password VARCHAR(100));
CREATE TABLE comments (idComments INT PRIMARY KEY, url TEXT, comment TEXT, user VARCHAR(100), author VARCHAR(255));
```

2. Set a [YouTube Data API key](https://developers.google.com/youtube/v3/getting-started) in the `YOUTUBE_API_KEY` environment variable.
3. Start the app:

```bash
mvn clean javafx:run
```

This was a learning project: passwords are stored as plain text, so don't reuse a real one.
