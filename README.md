# Visu_SQL

A tiny, zero-dependency visual SQL schema designer for learning how database tables relate to each other.

Everything lives in a single file: [`index.html`](index.html). No build step, no server, no install.

## Features

- **Create tables and columns**: name, type, and PK / NN (not null) / UQ (unique) toggles
- **Connect tables**: drag from a column's dot to another column to draw a relationship (N → 1)
- **Import SQL**: paste `CREATE TABLE` statements or load a `.sql` file and see the relationships instantly
  (inline `REFERENCES`, table-level `FOREIGN KEY`, and `ALTER TABLE ... ADD FOREIGN KEY`)
- **Export SQL**: turns your diagram into `CREATE TABLE` statements with foreign keys
- **Pan / zoom / fit**, drag tables around, autosaves to your browser (localStorage)

## Run it

Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000. To host it free, enable **GitHub Pages** (Settings → Pages → deploy from `main`, root).

## Try it

Click **Import SQL**, choose [`examples/shop.sql`](examples/shop.sql), and hit **Replace diagram**.

## Limitations

- Reads SQL text only; it does not connect to a live database (export your schema as SQL first, e.g. `pg_dump --schema-only`)
- Dialect-specific syntax may not import cleanly
- Single user; data is stored per browser

## License

MIT
