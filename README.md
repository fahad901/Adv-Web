# Gridline Arcade

Gridline Arcade is an Advanced Web Development course project with 12 browser games. Players can browse the catalogue, create an account, mark favourites, track scores, and view leaderboards. Signed-in players can save progress in the three adventure and action games. Administrators can manage the game catalogue, quiz content, accounts, messages, and site settings.

## 1. How the application was developed

1. **Part 2 prototype.** The front end began as a 15-page HTML, CSS, and JavaScript prototype. [`part2/build_pages.py`](part2/build_pages.py) generates the HTML pages from shared templates, and [`part2/server.py`](part2/server.py) serves the standalone Python demo. The original games were Tic-Tac-Toe, Slide Puzzle, and Quiz Challenge.
2. **Part 3 integration.** PHP pages use [`layout.php`](layout.php) for the shared header, sidebar, messages, and footer. [`config.php`](config.php) provides the PDO connection, session handling, role checks, and common helpers. PHP processes forms and uses prepared statements to read and update MySQL. Passwords are stored as hashes, and form handlers use CSRF tokens.
3. **Arcade expansion.** JavaScript handles gameplay and submits scores to [`save-score.php`](save-score.php). Mossvale runs in [`games/mossvale/`](games/mossvale/). Iron Frontier and Last Outpost share [`combat.js`](combat.js) and a Canvas first-person renderer in [`fps-renderer.js`](fps-renderer.js). The animated layout uses [`arcade-stage.css`](arcade-stage.css) and [`arcade-motion.js`](arcade-motion.js).
4. **Account saves.** [`game-platform.js`](game-platform.js) keeps browser checkpoints and syncs signed-in saves through [`progress.php`](progress.php). Save revisions prevent a stale tab from overwriting a newer checkpoint. A unique run token prevents a retried result submission from recording the same score twice.

## 2. Database structure

[`gridline_arcade.sql`](gridline_arcade.sql) creates the `gridline_arcade` database in MySQL or MariaDB using InnoDB and `utf8mb4`. All 12 tables have an auto-incrementing `id` primary key, a `created_at` timestamp, and a `created_by` field.

| Table | Data and relationships |
| --- | --- |
| `users` | Unique username and email, password hash, account role and status, bio, and last login. |
| `admin_settings` | Site configuration stored under unique setting keys, including registration, quiz length, and session timeout. |
| `games` | Unique URL-friendly slug, title, category, page URL, display order, and active status. |
| `scores` | Score, player, and game. `user_id` references `users` and `game_id` references `games`. |
| `question_categories` | Unique category name and optional description for the quiz bank. |
| `questions` | Question text, four answer options, and the correct option index. An optional `category_id` references `question_categories`. |
| `password_resets` | User, unique SHA-256 token hash, and expiration time. `user_id` references `users`. |
| `contact_messages` | Sender name, email, message, and read status. An optional `user_id` references `users`. |
| `login_logs` | Registration, login, logout, and timeout events with request details. An optional `user_id` references `users`. |
| `favorites` | Links a user to a game. The user and game pair is unique. |
| `game_progress` | Stores one JSON checkpoint per user and game. The `revision` field tracks successive saves. |
| `game_run_results` | Records a completed run. The combination of user, game, and run token is unique. |

A user and a game can each have multiple scores. The favourites table links many users to many games. Deleting a user removes their scores, favourites, reset tokens, checkpoints, and completed-run records. Login logs and contact messages are retained with their user reference cleared. Deleting a quiz category leaves its questions available without a category.

## 3. Webpage structure

| Area | Pages | Access and purpose |
| --- | --- | --- |
| Home and catalogue | [`index.php`](index.php), [`games.php`](games.php) | Browse games and return to the last played title. Signed-in players can mark favourites. |
| Classic games | [`tictactoe.php`](tictactoe.php), [`puzzle.php`](puzzle.php), [`quiz.php`](quiz.php) | Play Tic-Tac-Toe, Slide Puzzle, and Quiz Challenge. The quiz reads its questions from MySQL. |
| Additional arcade games | [`memory.php`](memory.php), [`snake.php`](snake.php), [`guess.php`](guess.php), [`reaction.php`](reaction.php), [`hangman.php`](hangman.php), [`rps.php`](rps.php) | Play Memory Match, Snake, Number Guess, Reaction Test, Hangman, and Rock Paper Scissors. |
| Adventure and action | [`mossvale.php`](mossvale.php), [`iron-frontier.php`](iron-frontier.php), [`last-outpost.php`](last-outpost.php) | Play Mossvale: The Hollow Below, Iron Frontier’s five missions, and Last Outpost’s ten waves. Account saves require sign-in. |
| Account access | [`register.php`](register.php), [`login.php`](login.php), [`forgot-password.php`](forgot-password.php), [`reset-password.php`](reset-password.php) | Register, sign in, or complete the local demo password reset. |
| Player profile and history | [`profile.php`](profile.php), [`edit-profile.php`](edit-profile.php), [`history.php`](history.php) | Signed-in players can view stats, favourites, and play history, or edit their profile. |
| Leaderboard | [`leaderboard.php`](leaderboard.php) | Browse rankings and filter by game. |
| About and contact | [`about.php`](about.php) | Read about the project and submit a contact message. |
| Administration | [`admin.php`](admin.php) | Admin-only dashboard for settings, games, quiz categories and questions, users, messages, and login logs. |

The PHP pages sit beside `index.php` in the application folder. [`favorite.php`](favorite.php), [`logout.php`](logout.php), [`save-score.php`](save-score.php), and [`progress.php`](progress.php) handle actions from those pages. The [Part 2 prototype](part2/README.md) has its own generated pages under `part2/public/`.

## 4. Tools and languages

| Technology | Use |
| --- | --- |
| HTML5 and CSS3 | Page structure, responsive layout, game cards, and animations. |
| Vanilla JavaScript and Canvas | Gameplay, browser saves, first-person rendering, and asynchronous JSON requests. |
| PHP 8 with PDO MySQL | Server-rendered pages, form processing, authentication, sessions, and database access. |
| MySQL or MariaDB | Stores accounts, game data, quiz content, scores, and saves. |
| XAMPP, Apache, and phpMyAdmin | Run PHP locally and import the database. |
| Python 3 | Builds and serves the standalone Part 2 prototype. The Part 3 application runs on PHP. |
| Visual Studio Code, Git, and GitHub | Editing, version control, and submission. |

## 5. Setup and deployment

### Run locally with XAMPP on Windows

1. Install XAMPP with PHP 8 and the PDO MySQL driver. Start **Apache** and **MySQL** in the XAMPP Control Panel.
2. Copy the application folder into `C:\xampp\htdocs\Gridline_Arcade_Animated`. Confirm `index.php`, `config.php`, and `gridline_arcade.sql` are directly inside that folder.
3. Open [phpMyAdmin](http://localhost/phpmyadmin/). Select **Import**, choose [`gridline_arcade.sql`](gridline_arcade.sql), and select **Go**. A fresh import creates the database and adds the 12 game entries, sample quiz questions, and demo accounts.
4. Check `DB_HOST`, `DB_NAME`, `DB_USER`, and `DB_PASS` in [`config.php`](config.php). The local defaults are `localhost`, `gridline_arcade`, `root`, and an empty password. Update them if your XAMPP installation uses different settings.
5. Open [Gridline Arcade](http://localhost/Gridline_Arcade_Animated/). Register or sign in, finish a game, and check **History** or **Leaderboard**. Open the game library to confirm the three adventure and action games are present.

The project’s seed data includes local test accounts for both player and admin roles. See the demo account comments in [`gridline_arcade.sql`](gridline_arcade.sql) for the local credentials and [`EXPANSION_GUIDE.md`](EXPANSION_GUIDE.md) for game controls and updates to an existing database.

### Deploy to a PHP host

1. Use a host with PHP 8, PDO MySQL, HTTPS, and a MySQL or MariaDB database. Set the web entry point to the application folder containing `index.php`.
2. Import `gridline_arcade.sql` into the hosted database. If the host preassigns the database name, update the SQL’s `CREATE DATABASE` and `USE` statements to match the host’s import instructions.
3. Configure the four database constants using a private database account. Keep the live password out of Git and block public access to SQL dumps and development files.
4. Remove or change the seeded demo accounts before public access. Update the password reset flow to deliver links by email. In the classroom build, the reset link appears on screen. For a public competitive leaderboard, add server-side verification of browser-submitted results.
5. Open the HTTPS URL and check registration, login, the catalogue, scores, and account saves. GitHub hosts the submission repository. Running the full application requires a PHP and database host.

