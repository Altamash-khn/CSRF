# CSRF Learning Project (Secure vs Attacker Site)

This project demonstrates **Cross-Site Request Forgery (CSRF)** using two separate applications:

- **my-site (Original secure site)** – uses sessions, MongoDB, and CSRF protection.
- **attacker-site** – a malicious website attempting to perform unauthorized transactions on behalf of users.

---

## What is CSRF?

CSRF is an attack where a malicious site forces a logged‑in user to perform an action on another website **without their consent**.

Example:  
A user is logged into a bank site → visits an attacker site → attacker auto-submits a hidden form → money gets transferred.

---

## Technologies Used

- **Node.js**
- **Express.js**
- **MongoDB**
- **connect-mongodb-session**
- **bcryptjs**
- **EJS templating**
- **@dr.pogodin/csurf (CSRF protection)**

---

##  How to Run the Project

### 1️⃣ Start MongoDB

This project requires a running MongoDB server:

```bash
mongod
```

Ensure MongoDB is running on:

```
mongodb://localhost:27017
```

Collections used:

- `security.users`
- `security.transactions`

---

## 2️⃣ Install dependencies for both apps

### my-site

```bash
cd my-site
npm install
```

### attacker-site

```bash
cd attacker-site
npm install
```

---

## 3️⃣ Start the apps

### Start secure site

```bash
cd my-site
node app.js
```

Runs at:

```
http://localhost:3000
```

### Start attacker site

```bash
cd attacker-site
node app.js
```

Runs at:

```
http://localhost:1000
```

---

#  Testing CSRF Attack (When CSRF Protection is Disabled)

To see the attack in action:

### 1. REMOVE the CSRF middleware from **my-site/app.js**

Comment out:

```js
const csrf = require("@dr.pogodin/csurf");
app.use(csrf());
```

### 2. REMOVE CSRF hidden field from transaction form:

```html
<input type="hidden" name="_csrf" value="<%= locals.csrfToken %>" />
```

### 3. Restart the my-site server.

---


### STEP 1: Open the real site

Login at:

```
http://localhost:3000/login
```

Keep the tab open (user is authenticated).

---

### STEP 2: Open attacker site

```
http://localhost:1000/transaction
```

This page contains:

```html
<form action="http://localhost:3000/transaction" method="POST">
  <input type="hidden" name="recipient" value="badguy@test.com" />
  <input type="hidden" name="amount" value="1000" />
</form>
```

If submitted, it sends money **as if the logged-in user submitted it**.

---

### STEP 3: Check MongoDB

```bash
use security
db.transactions.find().pretty()
```

You will see something like:

```json
{
  "sender": "victim@gmail.com",
  "recipient": "badguy@test.com",
  "amount": 1000
}
```

 **Attack Successful** (when CSRF is disabled)

---

#  Testing CSRF Attack With Protection Enabled

When CSRF is ON:

```js
app.use(csrf());
```

And the transaction form includes:

```html
<input type="hidden" name="_csrf" value="<%= locals.csrfToken %>" />
```

###  The attack fails because:

- Attacker **cannot read** the CSRF token.
- Attacker cannot add a valid token to the forged request.
- The real site rejects the request with a **403 Invalid CSRF Token** error.

---

#  What This Project Teaches

- How CSRF works in real-world apps
- How express-session + cookies allow attacks
- How hidden auto-submitting forms are used by attackers
- How CSRF tokens stop unauthorized requests
- Why SameSite cookies matter
- Why you must protect sensitive routes such as `/transaction`

---
