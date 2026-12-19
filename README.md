# FoundIt — Lost & Found Reporting and Search System

> *"Lost something? Let's find it together."*

**FoundIt** is a centralized web application for reporting lost items and searching for found items within a university. It helps students, faculty, and staff post listings, search, submit clues, verify ownership, and arrange item returns quickly and securely.

🔗 **Live Demo:** [https://foundit-online.infinityfreeapp.com/?i=1](https://foundit-online.infinityfreeapp.com/?i=1)

---

## ✨ Features

### 👤 For General Users (User)
1. **Home:** Quick Search bar with popular category tags (`Bags`, `Electronics`, `Cards`, `Keys`), real-time statistics (Lost Reports / Found Items / Returned to Owners), and recent listings.
2. **Register:** Create an account with full name, email, student ID (optional), and password.
3. **Login:** Authenticate to manage posts, submit item claims/clues, and view poster contact information (phone numbers and social media handles are hidden from unauthenticated users to prevent spam).
4. **Search:** Keyword search with multi-criteria filters including post type (Lost / Found), category, color, and location. Supports switching between Grid and List views.
5. **Report Lost Item:** Post a lost item with details, location, date, image upload (supports `JPG`, `PNG`, `WEBP` up to 5 MB), and contact channels (Phone number, LINE ID, Facebook, Instagram).
6. **Report Found Item:** Post a found item along with safety guidance advising not to disclose specific details used to verify ownership.
7. **Manage Posts:** View, edit, update post status (`Searching`, `Found`, `Returned`), delete posts, and review item claims.
8. **Notifications:** Receive notifications when someone submits a claim or clue, displaying the message and contact details.
9. **Account Settings:** Edit personal information, including phone number and LINE ID to be used as default values when creating posts.
10. **Dark Mode:** Supports toggling between light and dark themes from the top navigation bar, with the selected preference saved in the browser.

### 🛡️ For Administrators (Admin)
11. **Admin Dashboard:** Displays overall statistics, a bar chart of monthly posts over the past 6 months, a donut chart showing the most common categories, and permissions to manage all posts in the system.
12. **Reports:** Filter data by date range and post type, calculate the successful return rate (%), with **Print** and **Export CSV** functionality.

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3 (Responsive Design + Dark Mode), Vanilla JavaScript, [Lucide Icons](https://lucide.dev/), Google Fonts (`Prompt`)
- **Backend:** PHP (JSON API under the `api/` directory)
- **Database:** MySQL / MariaDB (connected via PHP PDO `utf8mb4` with automatic deletion of posts returned for more than 3 days)
- **Deployment:** [InfinityFree](https://www.infinityfree.com/) (supports running on Localhost with XAMPP)

---

## 🗄️ Database Schema

The database consists of 4 main tables (view the ERD at [Figma ER Diagram](https://www.figma.com/design/Hwqa67Li0YdzYMPTvCcojP/Untitled?node-id=0-1&t=CbiCh4EATkcZdHJO-1)):

| Table | Description | Key Columns |
|---|---|---|
| `users` | User accounts and roles | `id`, `student_id`, `fullname`, `email`, `password_hash`, `phone`, `line_id`, `role` (`user`/`admin`) |
| `items` | Lost and found item posts | `id` (`FI-001`), `user_id`, `type` (`lost`/`found`), `title`, `category`, `color`, `location`, `event_date`, `status` (`searching`/`found`/`returned`), `returned_at`, `image`, `contact_*` |
| `claims` | Item claim / ownership verification requests | `id`, `item_id`, `user_id`, `claim_text`, `contact_info`, `status` (`pending`/`approved`/`rejected`) |
| `clues` | Clues submitted by users to post owners | `id`, `item_id`, `user_id`, `message`, `contact_info` |

---

## 🚀 Local Setup

1. **Clone the project** into XAMPP's `htdocs` directory (e.g., `/Applications/XAMPP/htdocs/FoundIT` or `C:\xampp\htdocs\FoundIT`):
   ```bash
   git clone https://github.com/<your-username>/FoundIT.git
   ```
2. **Create the MySQL database:**
   - Open **phpMyAdmin** and create a database named `foundit_db` (Collation: `utf8mb4_unicode_ci`)
   - Import the `foundit_db.sql` file
3. **Configure the database connection:**
   - For Localhost (XAMPP): the default settings in `api/db.php` are `host: 127.0.0.1`, `db: foundit_db`, `user: root`, `pass: ""`
   - For hosting deployment (e.g., InfinityFree): copy `api/db.local.example.php` to `api/db.local.php` and enter your actual database credentials (`db.local.php` is listed in `.gitignore` so it is not pushed to GitHub)
4. **Launch the web app:**
   - Start Apache and MySQL in XAMPP
   - Access the app via `http://localhost/FoundIT/`

---

## 📁 Project Structure

```text
FoundIT/
├── index.php / index.html      # Home page
├── search.html                 # Search and filter items page
├── report-lost.html            # Report lost item page
├── report-found.html           # Report found item page
├── login.html / register.html  # Login and registration pages
├── api/
│   ├── db.php                  # PDO database connection and helpers
│   ├── auth.php                # Registration / login / profile API
│   ├── items.php               # Post management API (CRUD + status)
│   └── claims.php              # Claims and clues API
├── assets/
│   ├── css/                    # Stylesheets (style, components, responsive)
│   ├── js/                     # Frontend scripts (app, search, mock-data, etc.)
│   └── images/                 # Icons and illustrations
└── foundit_db.sql              # Database schema and initial seed data
```

---

## 👥 Contributors

- `นายสราวุฒิ พรมโคตร`
- `นายจิรเมธ จุ้ยกำจร`
- `นายปัญจพล สุวรรณรังษี`
