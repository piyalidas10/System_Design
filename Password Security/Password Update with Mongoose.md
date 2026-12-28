# Password Update in Node.js + Express + MongoDB (Mongoose)

This note highlights an important difference between Mongoose **document middleware** (`save`) and **query middleware** (`updateOne`).

If your password hashing logic exists only inside a `pre('save')` hook, calling `updateOne()` will **not** automatically execute that hashing logic. The safest approach is to handle password updates explicitly or implement dedicated query middleware.

---

## 1. Why does `pre('save')` not work with `updateOne()`?

Consider this Mongoose schema:

```javascript
const userSchema = new mongoose.Schema({
    username: String,
    email: String,
    password: String
});

userSchema.pre('save', async function (next) {
    this.password = await bcrypt.hash(this.password, 10);
    next();
});
```

**During registration:**

```javascript
const user = new User({
    username: "Piyali",
    email: "piyali@example.com",
    password: "mypassword123"
});

await user.save();
```

✅ Hashing runs, because `save()` triggers the `pre('save')` middleware.

**But consider a password update:**

```javascript
await User.updateOne(
    { email: "piyali@example.com" },
    { $set: { password: "newpassword123" } }
);
```

❌ Save middleware does **not** run. Why?

- `save()` operates on a Mongoose **document**.
- `updateOne()` operates on a database **query**.
- `updateOne()` does not load the document and call its `save()` method.

Therefore, the password could accidentally be stored as **plain text**.

---

## 2. Recommended solution: Load the document and use `save()`

For password changes, this approach reuses your existing hashing middleware.

**Password update API:**

```javascript
const updatePassword = async (req, res) => {
    try {
        const { newPassword } = req.body;

        // Find the user
        const user = await User.findById(req.user.id);

        if (!user) {
            return res.status(404).json({
                message: "User not found"
            });
        }

        // Assign the new plain-text password
        user.password = newPassword;

        // Triggers pre('save')
        await user.save();

        return res.status(200).json({
            message: "Password updated successfully"
        });

    } catch (error) {
        return res.status(500).json({
            message: "Something went wrong"
        });
    }
};
```

**Your existing middleware handles the hashing:**

```javascript
userSchema.pre('save', async function () {
    if (!this.isModified('password')) {
        return;
    }

    this.password = await bcrypt.hash(this.password, 12);
});
```

**Execution flow:**

```
User submits new password
        │
        ▼
User.findById()
        │
        ▼
user.password = newPassword
        │
        ▼
user.save()
        │
        ▼
pre('save') executes
        │
        ▼
bcrypt.hash(newPassword, 12)
        │
        ▼
MongoDB stores the new bcrypt hash
```

> `isModified('password')` prevents hashing again when you update an unrelated field, such as the username.

---

## 3. Alternative: Use `pre('updateOne')` middleware

What if you specifically want to use `updateOne()`? You can create **query middleware**:

```javascript
userSchema.pre('updateOne', async function () {

    const update = this.getUpdate();

    if (!update || Array.isArray(update)) {
        throw new Error("Unsupported update operation");
    }

    const password =
        update.$set?.password ?? update.password;

    if (password) {

        const hashedPassword =
            await bcrypt.hash(password, 12);

        if (update.$set?.password !== undefined) {
            update.$set.password = hashedPassword;
        } else {
            update.password = hashedPassword;
        }

        this.setUpdate(update);
    }
});
```

Now:

```javascript
await User.updateOne(
    { _id: userId },
    {
        $set: {
            password: "newpassword123"
        }
    }
);
```

**Execution flow:**

```
User.updateOne()
       │
       ▼
pre('updateOne')
       │
       ▼
Read update query
       │
       ▼
Extract new password
       │
       ▼
bcrypt.hash()
       │
       ▼
Replace plain password with hash
       │
       ▼
Execute MongoDB update
```

> ⚠️ **Important:** This is an illustrative implementation, **not a complete security boundary**. A production implementation must also handle or reject other update operators, prevent password changes through generic update endpoints, and account for other write methods that may bypass this middleware. Never allow aggregation-pipeline updates to bypass your password policy.

---

## 4. Which approach should you choose?

| Approach                          | Hashing works?               | Recommendation   |
| --------------------------------- | ---------------------------- | ---------------- |
| `save()` + `pre('save')`          | Yes                          | ⭐ Best choice    |
| `updateOne()` + `pre('updateOne')` | Yes, with correct middleware | Use when necessary |
| `updateOne()` without hashing     | No                           | ❌ Avoid          |
| Hash explicitly in a service      | Yes                          | Good alternative |

---

## 5. Three important security considerations

1. **Verify the old password.** For a normal password-change operation, ask the user for their current password and verify it using `bcrypt.compare()` before accepting the new password. Password *resets* should use a separate verified reset-token flow.
2. **Prevent double hashing.** Your `pre('save')` hook should check `isModified('password')`. Never hash an existing bcrypt hash again.
3. **Protect every update path.** Don't assume `pre('updateOne')` covers `updateMany()`, `findOneAndUpdate()`, `replaceOne()`, or `bulkWrite()`. Each has its own middleware behavior. Restrict password writes to a dedicated service.

See the official Mongoose Middleware documentation and the Mongoose `findOneAndUpdate` guide.

---

## 6. Recommended architecture for a Node.js authentication app

Keep the architecture simple:

- **Registration** → `create()` → `pre('save')` → bcrypt hash.
- **Login** → `bcrypt.compare()` → authentication.
- **Password change** → fetch document → verify old password → assign new password → `save()` → bcrypt hash.
- **Profile update** → fetch document → update permitted fields → `save()`.

> **Key lesson:** `pre('save')` is **document middleware**, whereas `pre('updateOne')` is **query middleware**. They are two different middleware lifecycles. Understanding this distinction helps prevent accidental plain-text password storage in real-world Node.js applications.

---

# Complete Implementation

For a Node.js + Express + MongoDB authentication application, use **`findById()` + `bcrypt.compare()` + `save()`** for password updates. This is safer and easier to maintain than trying to hash passwords inside every possible Mongoose update operation.

## 1. Install dependencies

```bash
npm install express mongoose bcryptjs dotenv
```

## 2. User model – `models/User.js`

This model handles password hashing automatically whenever a new password is assigned and the document is saved.

```javascript
const mongoose = require("mongoose");
const bcrypt = require("bcryptjs");

const userSchema = new mongoose.Schema(
  {
    username: {
      type: String,
      required: true,
      trim: true
    },

    email: {
      type: String,
      required: true,
      unique: true,
      lowercase: true,
      trim: true
    },

    password: {
      type: String,
      required: true,
      select: false
    }
  },
  {
    timestamps: true
  }
);

// Password hashing middleware
userSchema.pre("save", async function () {

  // Hash only when password is newly created or modified
  if (!this.isModified("password")) {
    return;
  }

  this.password = await bcrypt.hash(this.password, 12);
});

// Compare entered password with stored hash
userSchema.methods.comparePassword = async function (enteredPassword) {

  return bcrypt.compare(enteredPassword, this.password);

};

module.exports = mongoose.model("User", userSchema);
```

**Why `isModified('password')`?**
Suppose the user updates their username. The password hasn't changed, so bcrypt should not hash the existing password again.

## 3. Authentication controller – `controllers/authController.js`

```javascript
const User = require("../models/User");

// REGISTER
exports.register = async (req, res) => {
  try {
    const { username, email, password } = req.body;

    const existingUser = await User.findOne({ email });

    if (existingUser) {
      return res.status(409).json({
        message: "Email already registered"
      });
    }

    // pre('save') automatically hashes password
    const user = new User({
      username,
      email,
      password
    });

    await user.save();

    return res.status(201).json({
      message: "Registration successful"
    });

  } catch (error) {
    return res.status(500).json({
      message: "Registration failed"
    });
  }
};


// LOGIN
exports.login = async (req, res) => {
  try {
    const { email, password } = req.body;

    // Explicitly include password because select:false
    const user = await User.findOne({ email }).select("+password");

    if (!user) {
      return res.status(401).json({
        message: "Invalid email or password"
      });
    }

    // No decryption: bcrypt compares the entered password
    // against the stored hash.
    const isMatch = await user.comparePassword(password);

    if (!isMatch) {
      return res.status(401).json({
        message: "Invalid email or password"
      });
    }

    return res.status(200).json({
      message: "Login successful",
      user: {
        id: user._id,
        username: user.username,
        email: user.email
      }
    });

  } catch (error) {
    return res.status(500).json({
      message: "Login failed"
    });
  }
};


// CHANGE PASSWORD
exports.changePassword = async (req, res) => {
  try {
    const { currentPassword, newPassword } = req.body;

    // req.user.id should come from authentication middleware
    const user = await User.findById(req.user.id).select("+password");

    if (!user) {
      return res.status(404).json({
        message: "User not found"
      });
    }

    // Step 1: Verify existing password
    const isMatch = await user.comparePassword(currentPassword);

    if (!isMatch) {
      return res.status(400).json({
        message: "Current password is incorrect"
      });
    }

    // Step 2: Assign new plain-text password
    user.password = newPassword;

    // Step 3: Save document
    // pre('save') automatically hashes new password
    await user.save();

    return res.status(200).json({
      message: "Password changed successfully"
    });

  } catch (error) {
    return res.status(500).json({
      message: "Password update failed"
    });
  }
};
```

## 4. Authentication middleware – `middleware/authMiddleware.js`

The password-change API must be accessible only to authenticated users.

Install JWT:

```bash
npm install jsonwebtoken
```

```javascript
const jwt = require("jsonwebtoken");

exports.protect = (req, res, next) => {
  try {
    const authHeader = req.headers.authorization;

    if (!authHeader || !authHeader.startsWith("Bearer ")) {
      return res.status(401).json({
        message: "Authentication required"
      });
    }

    const token = authHeader.split(" ")[1];

    const decoded = jwt.verify(
      token,
      process.env.JWT_SECRET
    );

    req.user = {
      id: decoded.id
    };

    next();

  } catch (error) {
    return res.status(401).json({
      message: "Invalid or expired token"
    });
  }
};
```

## 5. Update login to generate a JWT

Add this after successful password comparison in your login controller:

```javascript
const jwt = require("jsonwebtoken");

const token = jwt.sign(
  { id: user._id },
  process.env.JWT_SECRET,
  { expiresIn: "1h" }
);

return res.status(200).json({
  message: "Login successful",
  token
});
```

## 6. Routes – `routes/authRoutes.js`

```javascript
const express = require("express");

const router = express.Router();

const {
  register,
  login,
  changePassword
} = require("../controllers/authController");

const { protect } = require("../middleware/authMiddleware");

// Public APIs
router.post("/register", register);
router.post("/login", login);

// Protected API
router.put("/change-password", protect, changePassword);

module.exports = router;
```

## 7. Environment variables – `.env`

```env
PORT=3000
MONGO_URI=mongodb://localhost:27017/auth_demo
JWT_SECRET=replace_with_a_long_random_secret
```

> Do not commit `.env` to Git.

## 8. Server entry point – `server.js`

```javascript
require("dotenv").config();

const express = require("express");
const mongoose = require("mongoose");

const authRoutes = require("./routes/authRoutes");

const app = express();

app.use(express.json());

app.use("/api/auth", authRoutes);

mongoose
  .connect(process.env.MONGO_URI)
  .then(() => {
    console.log("MongoDB connected");

    app.listen(process.env.PORT || 3000, () => {
      console.log("Server running");
    });
  })
  .catch((error) => {
    console.error("Database connection failed", error);
    process.exit(1);
  });
```

## 9. Test the APIs

| API                         | Method | Authentication |
| --------------------------- | ------ | -------------- |
| `/api/auth/register`        | POST   | No             |
| `/api/auth/login`           | POST   | No             |
| `/api/auth/change-password` | PUT    | Bearer token   |

**Change-password request:**

```json
{
  "currentPassword": "oldpassword123",
  "newPassword": "newpassword456"
}
```

Pass the JWT in the Authorization header:

```http
Authorization: Bearer <your_jwt_token>
```

## 10. Final execution flow

**Registration**

1. Receive plain-text password.
2. `user.save()` executes.
3. `pre('save')` hashes password using bcrypt.
4. MongoDB stores the hash.

**Login**

1. Fetch stored password hash.
2. `bcrypt.compare()` verifies password.
3. Generate JWT after successful verification.

**Password update**

1. Verify JWT and identify user.
2. Fetch user with `.select("+password")`.
3. Verify current password using `bcrypt.compare()`.
4. Assign new password.
5. `user.save()` triggers `pre('save')`.
6. New bcrypt hash gets stored in MongoDB.

> **Production improvements:** Add password-strength validation, login rate limiting, and session/token revocation after password changes. Also use HTTPS and a securely generated JWT secret.

> **Recommendation:** Keep password changes on `save()` rather than `updateOne()`. This gives you one consistent password-hashing mechanism for registration and password updates, reducing the chance of accidentally storing plain-text passwords.

---

# Password Update – Focused Version

## Route

```javascript
router.put(
  "/update-password",
  protect,
  updatePassword
);
```

(The `updatePassword` controller uses the same logic as `changePassword` above: fetch user with `.select("+password")` → `comparePassword()` → assign new password → `save()`.)

> **Important:** `req.user.id` must come from your authentication middleware, **not** from the request body. Also validate the new password's strength before saving.

---

# Password Update – Step-by-Step Flow

1. **User submits the password update request**
   - `currentPassword`
   - `newPassword`
2. **JWT authentication**
   - `protect` middleware verifies the JWT.
   - Extracts the authenticated user's ID.
   - Stores it in `req.user.id`.
3. **Fetch user from MongoDB**
   ```javascript
   const user = await User.findById(req.user.id)
     .select("+password");
   ```
4. **Check whether the user exists**
   - If not found, return `404 User not found`.
5. **Verify the current password**
   ```javascript
   const isMatch = await bcrypt.compare(
     currentPassword,
     user.password
   );
   ```
6. **Validate the current password**
   - If incorrect, return `400 Current password is incorrect`.
   - If correct, continue.
7. **Assign the new password**
   ```javascript
   user.password = newPassword;
   ```
8. **Save the user document**
   ```javascript
   await user.save();
   ```
9. **Execute Mongoose `pre('save')` middleware**
   - `isModified('password')` checks whether the password changed.
   - Since it changed, hashing executes.
10. **Generate the bcrypt hash**
    ```javascript
    user.password = await bcrypt.hash(
      user.password,
      12
    );
    ```
11. **Update MongoDB**
    - Store the newly hashed password.
    - Never store the plain-text new password.
12. **Send success response**
    ```json
    {
      "message": "Password updated successfully"
    }
    ```

## Visual execution flow

```
 1. User submits current + new password
                │
                ▼
 2. JWT authentication
                │
                ▼
 3. Fetch user from MongoDB
                │
                ▼
 4. Check user exists
                │
                ▼
 5. bcrypt.compare() — verify current password
                │
                ▼
 6. Assign new password
                │
                ▼
 7. user.save()
                │
                ▼
 8. pre('save') middleware executes
                │
                ▼
 9. isModified('password') → true
                │
                ▼
10. bcrypt.hash(newPassword, 12)
                │
                ▼
11. MongoDB stores new hash
                │
                ▼
12. Return success response
```

> **Key takeaway:** `bcrypt.compare()` verifies the old password, while `bcrypt.hash()` creates the new password hash. `user.save()` triggers the `pre('save')` middleware automatically.
