# Child Birth Forecasting System

Stores monthly birth counts and shows a forecast for a chosen year.

## Features

- View recorded birth data by month and year
- Forecast page for a selected year
- Admin login and profile

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables
- Chart.js

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/Child_Birth_Forecast.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here.zip`, `users/extract_here.zip`.
4. Create a MySQL database named `birth_forecast` and import `sql/birth_forecast.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `classes/db/db.php`.
6. Start Apache and MySQL, then open `http://localhost/Child_Birth_Forecast/`.

## Database tables

`data`, `login`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `api/` | API file |
| `classes/` | Database, CRUD and login classes |
| `config/` | Startup file |
| `library/` | Helper functions |
| `sql/` | Database file |
| `users/` | User files |

## Notes

- The forecast shown by `admin/result.php` includes a random component, so results change between page loads and should not be used for real planning.
