# Programming Concepts Reference Guide

**Author:** Christian  
**Date:** January 2026  
**Course:** Learning Full-Stack Development with Claude

---

## Table of Contents

1. [Client-Server Concepts](#client-server-concepts)
2. [HTTP & APIs](#http--apis)
3. [Development Tools](#development-tools)
4. [Internet Infrastructure](#internet-infrastructure)
5. [Databases & SQL](#databases--sql)
6. [Version Control (Git)](#version-control-git)
7. [JavaScript Concepts](#javascript-concepts)

---

## Client-Server Concepts

### Server
**Definition:** A program that waits for requests and sends responses.

**Analogy:** Hotel receptionist - always there, waiting for questions, knows what to do for each request type.

**What you built:** Node.js HTTP server, then Express server running on `localhost:3000`

---

### Client
**Definition:** The program making requests (usually a browser, but can be another server).

**Analogy:** Hotel guest asking the receptionist for things.

**In practice:** Your browser, fetch() calls from JavaScript

---

### Client-Server Architecture
**Definition:** Separation of concerns - frontend (client) handles UI, backend (server) handles data/logic.

**Why:** Security (keep secrets server-side), scalability (many clients, one server), specialization.

---

### Listening (Server)
**Definition:** Server is running and waiting for requests.

```javascript
app.listen(3000, () => {
  console.log('Server listening on port 3000');
});
```

**Receptionist analogy again:** Always at the desk, ready to help.

---

## HTTP & APIs

### HTTP Methods
**Definition:** Verbs that describe what action you want to perform.

- **GET** = Read ("get me this data")
- **POST** = Write/Create ("here's new data to store")
- **PUT** = Update/Replace
- **DELETE** = Remove

**Mental model:** GET=read, POST=write

---

### API (Application Programming Interface)
**Definition:** A way for programs to talk to each other. Exposes functionality/data through defined endpoints.

**Analogy:** Restaurant menu - shows what you can order (endpoints) and what you'll get back.

**Examples:** 
- Your `/data` endpoint (GET/POST)
- JSONPlaceholder `/users` endpoint
- Weather APIs, payment APIs, etc.

---

### JSON (JavaScript Object Notation)
**Definition:** Text format for structured data. Easy for both humans and computers to read.

**Why it matters:** Standard format for API communication.

```json
{"name": "Christian", "skill": "learning"}
```

---

### Routes
**Definition:** Different URLs your server responds to.

```javascript
app.get('/users', ...)  // route for /users
app.post('/data', ...)  // route for /data
```

**Analogy:** Different departments in a building - accounting on floor 2, HR on floor 3.

---

### Request/Response Cycle
**Definition:** The full flow of communication between client and server.

1. Client sends request → 
2. Server receives it → 
3. Server processes → 
4. Server sends response → 
5. Client receives response

**You saw this in Chrome DevTools Network tab.**

---

### Middleware
**Definition:** Code that runs BEFORE your route handlers. Processes requests on their way in.

**Analogy:** Airport security - everyone passes through before getting to their gate.

**Examples:**
```javascript
app.use(express.json());  // Parse JSON bodies
app.use(express.static('.')); // Serve static files
```

---

### Middleware Pattern
**Definition:** Chain of functions that process requests before they reach your route handlers.

**Think:** Assembly line - each station does one thing, passes it along.

---

### Rate Limiting
**Definition:** Restricting how many requests someone can make in a time period.

**Why:** Prevent abuse, save API costs, protect server from overload.

---

## Development Tools

### npm (Node Package Manager)
**Definition:** Tool for downloading and managing JavaScript libraries (other people's code).

**What happens:** `npm install express` downloads Express + all its dependencies into `node_modules/`

**Key files:**
- `package.json` - lists what your project needs
- `node_modules/` - contains the actual code (never commit this)

---

### Dependencies
**Definition:** Code your project relies on. Creates a tree - your project needs Express, Express needs 26 other packages, those need more...

**Why node_modules is huge:** One package you install might pull in 100+ dependencies.

---

### Localhost
**Definition:** Your own computer. IP address `127.0.0.1` or `::1` (IPv6).

**Why it matters:** When developing, your browser (client) and server both run on the same machine.

---

### Port
**Definition:** A number identifying which program on a computer should receive the request.

**Analogy:** Building = IP address, Apartment number = Port

`localhost:3000` = "my computer, program listening on port 3000"

---

### Environment (Development vs Production)
**Definition:** Where your code runs.

- **Development:** Your laptop, `localhost`, can break things
- **Production:** Real servers, users see this, must be stable

**Why it matters:** Different settings for each (debug logs on in dev, off in prod)

---

## Internet Infrastructure

### DNS (Domain Name System)
**Definition:** Translates human-readable names to IP addresses.

**Analogy:** Phone book - you know "Google," DNS knows the number `142.251.128.142`

**Process:** Type `google.com` → DNS lookup → returns IP → browser connects to that IP

---

### IP Address
**Definition:** Unique number identifying a computer on the internet.

**Types:**
- IPv4: `192.168.1.1` (older, running out)
- IPv6: `2800:3f0:4002:804::200e` (newer, way more addresses)

---

### Routing (Internet)
**Definition:** How data travels across the internet through multiple routers.

**You saw this:** `tracert google.com` showed 7 hops from your house to Google's servers.

**Analogy:** Mail delivery - passes through multiple post offices before reaching destination.

---

### HTTPS (vs HTTP)
**Definition:** Encrypted version of HTTP. Data is scrambled so routers in the middle can't read it.

**The "S"** = Secure

**Why it matters:** Without it, anyone at your ISP or coffee shop WiFi can see your passwords/data.

---

## Databases & SQL

### Database
**Definition:** Program designed for storing and querying large amounts of structured data.

**Why not just files:** Files are slow for large data, can't handle concurrent users, no complex queries.

**Types:**
- **SQL** (relational): PostgreSQL, MySQL, SQLite - data in tables with relationships
- **NoSQL**: MongoDB, Redis - flexible structure, different use cases

---

### SQL (Structured Query Language)
**Definition:** Language for talking to relational databases.

**The big 4 operations (CRUD):**
```sql
INSERT INTO users (name, skill) VALUES ('Alice', 'SQL');  -- Create
SELECT * FROM users WHERE skill = 'SQL';                  -- Read
UPDATE users SET skill = 'Expert' WHERE name = 'Alice';   -- Update
DELETE FROM users WHERE name = 'Bob';                     -- Delete
```

---

### Tables (in databases)
**Definition:** Like Excel spreadsheets - rows and columns.

**Example:**
```
users table:
id | name      | skill
1  | Christian | SQL Expert
2  | Alice     | Backend dev
```

---

### Primary Key
**Definition:** Unique identifier for each row in a table.

```sql
id INTEGER PRIMARY KEY AUTOINCREMENT
```

**Usually:** Auto-incrementing number (1, 2, 3...)

---

### Foreign Key
**Definition:** Column that references the primary key of another table. Creates relationships.

```sql
user_id INTEGER REFERENCES users(id)
```

**This is what makes JOINs possible.**

---

### JOIN (SQL)
**Definition:** Combine data from multiple tables based on a relationship.

**Why powerful:** Answer questions that span multiple tables.

```sql
SELECT users.name, skills.skill_name
FROM users
JOIN skills ON users.id = skills.user_id
```

**Requirement:** Tables must have a matching column (foreign key relationship).

---

## Version Control (Git)

### Git
**Definition:** Version control system - tracks changes to files over time.

**What it does:** Creates snapshots (commits) you can return to later.

**Not magic:** Just a program that maintains a hidden `.git` folder with your project's history.

---

### Repository (Repo)
**Definition:** A project folder tracked by Git.

**Created by:** `git init`

---

### Commit
**Definition:** A snapshot of your project at a specific moment.

**Analogy:** Saving your game - you can always load this save point later.

**How:**
```bash
git add file.js       # Stage changes
git commit -m "msg"   # Create snapshot
```

---

### Staging Area
**Definition:** Files marked to be included in the next commit.

**Why it exists:** Lets you commit only SOME changes, not everything.

**Commands:**
- `git add file.js` - stage this file
- `git add .` - stage everything

---

### Remote (Git)
**Definition:** A copy of your repo hosted somewhere else (usually GitHub).

**Commands:**
```bash
git remote add origin https://github.com/user/repo.git  # Connect to remote
git push  # Upload your commits
git pull  # Download others' commits
```

---

### .gitignore
**Definition:** File listing what Git should NOT track.

**Common entries:**
```
node_modules/   # Too big, can be reinstalled
*.db            # User data, not code
.env            # Secrets/passwords
```

---

## JavaScript Concepts

### Async/Await
**Definition:** JavaScript syntax for handling operations that take time (like API calls).

**Why needed:** Without it, code would continue before the response arrives.

```javascript
const response = await fetch('/data');  // Wait for response
const data = await response.json();     // Then parse it
```

**Old way:** Callback hell. New way: Clean, readable code.

---

### fetch()
**Definition:** JavaScript function for making HTTP requests.

```javascript
fetch('/data', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({name: 'test'})
})
```

**Works in:** Browser and Node.js (modern versions)

---

## Quick Reference: Common Commands

### Node.js
```bash
node server.js          # Run a JavaScript file
npm install package     # Install a package
npm install            # Install all dependencies from package.json
```

### Git
```bash
git init               # Create a new repo
git status             # See what changed
git add .              # Stage all changes
git commit -m "msg"    # Create snapshot
git push               # Upload to GitHub
git log                # View commit history
```

### SQL
```sql
-- Create table
CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT);

-- Insert data
INSERT INTO users (name) VALUES ('Alice');

-- Query data
SELECT * FROM users WHERE name = 'Alice';

-- Update data
UPDATE users SET name = 'Bob' WHERE id = 1;

-- Delete data
DELETE FROM users WHERE id = 1;

-- Join tables
SELECT users.name, skills.skill_name
FROM users
JOIN skills ON users.id = skills.user_id;
```

---

## Mental Models Summary

1. **Server = Receptionist** - Always waiting, knows how to respond to each request type
2. **API = Restaurant Menu** - Shows what you can order and what you'll get
3. **DNS = Phone Book** - Translates names to numbers
4. **Port = Apartment Number** - Which specific program on a computer
5. **Middleware = Airport Security** - Everyone passes through before reaching destination
6. **Git Commit = Game Save** - Snapshot you can return to
7. **HTTP GET = Read, POST = Write** - Basic operations on data
8. **Join = Combining Related Tables** - Like matching up employee records with department info

---

**End of Reference Guide**

*This guide was created during a hands-on learning course where we built a full-stack application from scratch, covering backend servers, databases, APIs, and version control.*