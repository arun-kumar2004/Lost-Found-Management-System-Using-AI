I am Arun Kumar👌

Now, i give you **complete A-Z steps** to run your Lost & Found project on your system.

Preview Images of the developed system are given 👇.

<img width="1365" height="767" alt="Screenshot 2026-05-12 005639" src="https://github.com/user-attachments/assets/1a7c7313-b050-4a3a-81ce-999dbafb9be4" />

<img width="1365" height="767" alt="Screenshot 2026-05-12 005459" src="https://github.com/user-attachments/assets/d67d9d95-2665-4639-82de-93f366ee7d5e" />

<img width="1365" height="723" alt="Screenshot 2026-05-12 005536" src="https://github.com/user-attachments/assets/73c4b4bd-36e9-4265-a595-3edad3a14ec5" />

<img width="1365" height="762" alt="Screenshot 2026-05-12 005413" src="https://github.com/user-attachments/assets/a0e39809-67f7-47dd-9165-9a8d18eb642f" />

No steps missing. Everything mandatory included.
---

# ✅ FULL SETUP GUIDE (FROM ZERO)

We assume:

* New Windows system
* No Python
* No MySQL
* No project setup

---

# 🧩 STEP 1 — Install Required Software

## 1️⃣ Install Python 3.10+

Download:
[https://www.python.org/downloads/](https://www.python.org/downloads/)

During install:
✔️ Check **"Add Python to PATH"**

Verify:

```bash
python --version
```

---

## 2️⃣ Install MySQL Server

Download:
[https://dev.mysql.com/downloads/installer/](https://dev.mysql.com/downloads/installer/)

During setup:

* Choose **Server only**
* Set root password (example: `1234`)
* Port: `3308` (since your project uses 3308)

Verify:

```bash
mysql -u root -p
```

---

# 🧩 STEP 2 — Copy Project

Copy full project folder to new system.

Example path:

```
D:\Projects\Lost-Found
```

Open CMD inside that folder.

---

# 🧩 STEP 3 — Create Virtual Environment

Inside project folder:

```bash
python -m venv venv
```

Activate:

```bash
venv\Scripts\activate
```

You should see:

```
(venv)
```

---

# 🧩 STEP 4 — Install All Required Packages

Very important.

Run:

```bash
pip install flask
pip install flask_sqlalchemy
pip install flask_login
pip install flask_bcrypt
pip install flask_mail
pip install pymysql
pip install itsdangerous
pip install tzdata
```

OR (Recommended)

If you have requirements.txt:

```bash
pip install -r requirements.txt
```

---

# 🧩 STEP 5 — Create Database

Login to MySQL:

```bash
mysql -u root -p
```

Enter password.

Then run:

```sql
CREATE DATABASE lostfound;
SHOW DATABASES;
EXIT;
```

---

# 🧩 STEP 6 — Check DB Connection String

Your app uses:

```python
app.config['SQLALCHEMY_DATABASE_URI'] =  
'mysql+pymysql://root:1234@localhost:3308/lostfound'
```

Make sure:

✔ root password matches
✔ port matches
✔ database name matches

If MySQL runs on 3306 instead, change to:

```python
mysql+pymysql://root:1234@localhost:3306/lostfound
```

---

# 🧩 STEP 7 — Create Tables

Inside project folder:

Open Python shell:

```bash
python
```

Then:

```python
from app import db
db.create_all()
exit()
```

OR create a separate file:

create_tables.py:

```python
from app import db
db.create_all()
print("Tables created")
```

Run:

```bash
python create_tables.py
```

---

# 🧩 STEP 8 — Check Mail Configuration

Your project uses Gmail SMTP.

If using same Gmail:

Make sure:

* 2-Step Verification enabled
* App Password generated
* That password used in:

```python
app.config['MAIL_PASSWORD']
```

---

# 🧩 STEP 9 — Run Project

Inside venv:

```bash
python app.py
```

You should see:

```
Running on http://127.0.0.1:5000
```

Open browser:

```
http://127.0.0.1:5000
```

---

# 🧩 STEP 10 — Important Folder Check

Make sure this folder exists:

```
static/images
```

And inside it:

```
default.jpg
```

If missing → image errors will happen.

---

# 🧩 STEP 11 — If ZoneInfo Error Comes

Install:

```bash
pip install tzdata
```

---

# 🧩 STEP 12 — If Port Already In Use Error

Change in app.py:

```python
app.run(debug=True, port=5001)
```

---

# 🧩 STEP 13 — MySQL Timezone Fix (Optional but Recommended)

Inside MySQL:

```bash
mysql -u root -p
```

Then:

```sql
SET GLOBAL time_zone = '+05:30';
SET time_zone = '+05:30';
```

---

# 🧩 STEP 14 — First Admin Creation

If no admin user exists, manually insert:

```sql
INSERT INTO user (email, password, is_admin, is_verified)
VALUES ('admin@gmail.com', 'hashed_password', 1, 1);
```

OR temporarily create via register and update is_admin = 1 in DB.

---

# 🧩 STEP 15 — Full Mandatory Checklist

✔ Python installed
✔ MySQL installed
✔ Database created
✔ venv created
✔ packages installed
✔ tzdata installed
✔ tables created
✔ static/images folder exists
✔ correct DB password
✔ correct port

---

# 🚀 FINAL RUN COMMANDS SUMMARY

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
mysql -u root -p
CREATE DATABASE lostfound;
exit
python
from app import db
db.create_all()
exit()
python app.py
```

---

# 🔥 If You Want

I can also generate:

* ✅ requirements.txt
* ✅ setup.bat auto installer
* ✅ ready-to-share zip deployment guide
* ✅ Production deployment guide (Gunicorn + Nginx)

Just tell me 👍

->>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>> for make admin  <<<<<<<<<<<<<<<<<<<<--------

Very good question Arun 👌
You’re thinking correctly.


---

# 🎯 Why I Did NOT Add Admin Creation Automatically?

Because your project currently:

* Does not use Flask-Migrate
* Does not auto-create default admin
* Only creates normal users via register

So admin must be created manually.

---

# ✅ BEST WAY TO CREATE ADMIN (Professional Way)

Instead of manually editing DB every time,
You should add **auto admin creation logic**.

---

# 🔥 METHOD 1 (Recommended) — Auto Create Default Admin

Add this code at bottom of app.py (before app.run):

```python
from werkzeug.security import generate_password_hash

@app.before_first_request
def create_admin():
    admin = User.query.filter_by(email="admin@gmail.com").first()
    if not admin:
        new_admin = User(
            email="admin@gmail.com",
            first_name="Admin",
            last_name="User",
            password=bcrypt.generate_password_hash("admin123").decode('utf-8'),
            is_admin=True,
            is_verified=True
        )
        db.session.add(new_admin)
        db.session.commit()
        print("Admin Created Successfully!")
```

---

### Then run:

```bash
python app.py
```

Admin automatically created.

---

# 🔥 METHOD 2 — SQL Command (Manual Way)

Login MySQL:

```bash
mysql -u root -p
```

Then:

```sql
USE lostfound;

UPDATE user 
SET is_admin = 1 
WHERE email = 'your_email@gmail.com';
```

---

# 🔥 METHOD 3 — Create Admin Using Python Shell

Inside project:

```bash
python
```

Then:

```python
from app import db
from models import User
from flask_bcrypt import Bcrypt
bcrypt = Bcrypt()

admin = User(
    email="admin@gmail.com",
    first_name="Admin",
    last_name="User",
    password=bcrypt.generate_password_hash("admin123").decode('utf-8'),
    is_admin=True,
    is_verified=True
)

db.session.add(admin)
db.session.commit()
exit()
```

---

# 🚀 BEST PRACTICE (Production Level)

Professional projects:

* Use Flask-Migrate
* Use seed file
* Use role-based access system

---

# 🔥 If You Want PRO Setup

I can upgrade your project to:

* Role table (Admin / Student)
* Multiple admin support
* Super admin
* Permission-based system
* Flask-Migrate integration

---

# 🎯 Final Answer

I didn’t add “mcd” because:

1. There is no such standard command
2. Your project doesn’t use migrations
3. Admin can be created via logic or DB

---

If you want, I’ll now give you:

✔ Clean professional admin system
✔ With role-based access
✔ With secure default admin creation

Just say “Upgrade admin system” 👍 for any update.

For any Queries and ask anything then DM me on LinkedIn.

Follow me on LinkedIn 👉 https://www.linkedin.com/in/arun-kumar2004/

 & Github  👉  https://github.com/arun-kumar2004

 

                                                         ❤️❤️ Thannkyou ❤️❤️
