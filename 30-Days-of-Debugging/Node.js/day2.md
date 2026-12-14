Aaj hum production-level backend bugs debug karenge. Focus rahega Express.js, MongoDB, API security aur asynchronous operations par.
🎯 Day 13 – Challenge 1: Express.js + MongoDB Debugging
Scenario
Tum ek User Management API bana rahe ho. Is API mein user ko update karne ka endpoint hai.

Developer ne ye code likha hai:
🧪 Buggy Code
const express = require("express");
const mongoose = require("mongoose");

const app = express();

app.use(express.json());

const User = mongoose.model("User", {
    name: String,
    email: String,
    age: Number
});

// Update User API
app.put("/users/:id", async (req, res) => {

    const userId = req.params.id;

    const { name, email, age } = req.body;

    const user = await User.findByIdAndUpdate(
        userId,
        {
            name,
            email,
            age
        }
    );

    if (!user) {
        res.status(404).json({
            message: "User not found"
        });
    }

    res.status(200).json({
        message: "User updated successfully",
        user: user
    });

});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
Your Tasks 🔍
Is code mein bugs identify karo:
1. User update karne ke baad API old user data kyun return kar sakti hai?
2. Agar user ID database mein exist nahi karti, toh kya problem hogi?
3. Invalid MongoDB ObjectId bhejne par kya hoga?
4. Agar request body mein age: "abc" bheja, toh kya problem aa sakti hai?
5. API mein try-catch kyun important hai?
6. Is endpoint mein security-related kya problems hain?
7. Corrected code likho.
Concepts covered
- findByIdAndUpdate()
- Mongoose validators
- MongoDB ObjectId
- Express error handling
- HTTP status codes
- Input validation
- Mass assignment vulnerability
Rule: Pehle khud attempt karna. Main tumhara code review karunga aur zarurat padne par progressive hints dunga.

Let's debug like backend engineers! 💻

1. Old data kyun return hota hai?
findByIdAndUpdate() by default update se pehle wala document return karta hai. Fix: { new: true } (ya returnDocument: "after") pass karo.

2. User ID exist nahi karti toh?
user null aayega, 404 response chala jayega, lekin return nahi hai, toh code aage badhkar dobara res.status(200).json(...) karega. Result: "Cannot set headers after they are sent" error. Fix: return res.status(404)...

3. Invalid ObjectId?
Mongoose CastError throw karega. try-catch nahi hai, toh unhandled promise rejection hoga, request hang ho sakti hai ya server crash. Pehle mongoose.isValidObjectId(id) check karo aur 400 return karo.

4. age: "abc"?
Mongoose Number cast fail karega, CastError aayega. Validators by default findByIdAndUpdate par run nahi hote, isliye runValidators: true do. Schema mein min, max, required bhi lagao.

5. try-catch kyun?
Async errors Express 4 mein automatically catch nahi hote. Bina try-catch ke unhandled rejection, hanging requests, aur server crash ho sakta hai. Proper 400/500 responses dene ke liye bhi zaroori hai.

6. Security problems:
- Koi authentication/authorization nahi: koi bhi kisi ka bhi data update kar sakta hai (IDOR).
- Mass assignment / undefined fields: agar field missing ho toh undefined pass hota hai; sirf allowed fields hi update hone chahiye (whitelist), aur sirf bheji gayi fields hi set karo.
- Input validation nahi: email format, type, length check nahi. Email par unique index bhi nahi.
- NoSQL injection risk: email: { "$ne": null } jaise object bheje ja sakte hain; types check karo.
- Pura user object return ho raha hai; sensitive fields (password etc.) hide karo.
7. Corrected code:

js
const express = require("express");
const mongoose = require("mongoose");

const app = express();
app.use(express.json());

const userSchema = new mongoose.Schema({
  name: { type: String, required: true, trim: true, minlength: 2 },
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true,
    match: [/^\S+@\S+\.\S+$/, "Invalid email"],
  },
  age: { type: Number, min: 0, max: 120 },
});

const User = mongoose.model("User", userSchema);

// TODO: yahan auth middleware lagao (JWT) aur check karo ki user sirf apna data update kare
app.put("/users/:id", async (req, res) => {
  try {
    const { id } = req.params;

    if (!mongoose.isValidObjectId(id)) {
      return res.status(400).json({ message: "Invalid user ID" });
    }

    // Whitelist: sirf allowed fields, aur sirf jo bheje gaye hain
    const allowed = ["name", "email", "age"];
    const updates = {};
    for (const key of allowed) {
      if (req.body[key] !== undefined) {
        if (typeof req.body[key] === "object") {
          return res.status(400).json({ message: `Invalid ${key}` });
        }
        updates[key] = req.body[key];
      }
    }

    if (Object.keys(updates).length === 0) {
      return res.status(400).json({ message: "No valid fields to update" });
    }

    const user = await User.findByIdAndUpdate(id, updates, {
      new: true,
      runValidators: true,
    });

    if (!user) {
      return res.status(404).json({ message: "User not found" });
    }

    return res.status(200).json({
      message: "User updated successfully",
      user,
    });
  } catch (err) {
    if (err.name === "ValidationError" || err.name === "CastError") {
      return res.status(400).json({ message: err.message });
    }
    if (err.code === 11000) {
      return res.status(409).json({ message: "Email already exists" });
    }
    console.error(err);
    return res.status(500).json({ message: "Internal server error" });
  }
});

app.listen(3000, () => console.log("Server running on port 3000"));
Raj! 🔥 Day 13 ka first challenge achhe se solve kiya hai. Tumne Mongoose, Express error handling aur API security ke concepts correctly connect kiye.

Tumhare answers mein 3 particularly important things hain:
- return after sending a response.
- runValidators: true with update queries.
- Whitelisting allowed fields instead of trusting req.body.
⚠️ 3 Important Corrections
1. Invalid ObjectId

Tumne kaha request hang ho sakti hai ya server crash ho sakta hai. More precisely, without proper error handling, Express 4 mein rejected async route promise automatically forward nahi hota. Actual behaviour version aur error-handling setup par depend karta hai.

2. Object validation

Tumhara check:
if (typeof req.body[key] === "object")
null ko bhi catch karega, which is good. Lekin arrays bhi objects hain. Better:
if (
    req.body[key] === null ||
    typeof req.body[key] !== "string" && key !== "age" ||
    Array.isArray(req.body[key])
) {
    return res.status(400).json({ message: `Invalid ${key}` });
}
Field-specific validation is even better.

3. Authentication vs Authorization

Dono alag concepts hain:
- Authentication: User kaun hai?
- Authorization: User ko ye particular resource update karne ki permission hai ya nahi?
Sirf JWT verify karna sufficient nahi hai. Ownership check bhi zaroori hai.
📊 Day 13 – Challenge 1 Completed
Next challenge mein database aur asynchronous operations ko debug karenge.
🧪 Challenge 2: MongoDB Race Condition & Duplicate Records
Scenario: Tum ek registration API bana rahe ho.

Developer ne ye code likha hai:
const express = require("express");
const mongoose = require("mongoose");

const app = express();
app.use(express.json());

const User = mongoose.model("User", {
    email: String,
    password: String
});

app.post("/register", async (req, res) => {
    const { email, password } = req.body;

    try {
        const existingUser = await User.findOne({ email });

        if (existingUser) {
            return res.status(409).json({
                message: "Email already registered"
            });
        }

        const user = await User.create({
            email,
            password
        });

        res.status(201).json({
            message: "Registration successful",
            user
        });

    } catch (error) {
        res.status(500).json({
            message: "Something went wrong"
        });
    }
});

app.listen(3000);
Your Tasks 🎯
1. Kya do users same email se simultaneously register kar sakte hain? Kaise?
2. findOne() check ke baad bhi duplicate records kaise create ho sakte hain?
3. MongoDB unique index is problem ko kaise solve karta hai?
4. password directly database mein store karna dangerous kyun hai?
5. Agar User.create() par duplicate key error E11000 aaye toh kya karoge?
6. Response mein pura user object return karna safe hai?
7. Corrected production-oriented code likho.
Hint: Is challenge ka main concept hai Race Condition.

Pehle khud attempt karo. 💻

1 & 2. Simultaneous duplicate registration (race condition)
Haan. Do requests ek saath aati hain, dono findOne() chalate hain, dono ko null milta hai (kyunki abhi tak koi insert nahi hua), phir dono create() kar dete hain. Check aur insert atomic nahi hain, isliye duplicate records ban jaate hain.

3. Unique index kaise solve karta hai?
unique: true MongoDB level par index banata hai. Database khud ensure karta hai ki ek hi insert succeed ho; doosra E11000 error ke saath fail hota hai. App-level check sirf friendly shortcut hai, asli guarantee DB deta hai. (Note: index build hone ke liye autoIndex on ho ya manually index banao, aur pehle se duplicate data ho toh index fail hoga.)

4. Plain password kyun dangerous?
DB leak, backup leak, ya insider access par saare passwords seedhe expose ho jaate hain. Log kai sites par same password use karte hain, toh damage bahut failta hai. Hamesha bcrypt/argon2 se hash karo (salt ke saath).

5. E11000 aaye toh?
catch mein error.code === 11000 check karo aur 409 Conflict return karo, 500 nahi.

6. Poora user return karna safe hai?
Nahi. Isme password (hash bhi) aa jayega. Sirf id aur email jaise safe fields return karo.

7. Corrected code

js
const express = require("express");
const mongoose = require("mongoose");
const bcrypt = require("bcrypt");

const app = express();
app.use(express.json());

const userSchema = new mongoose.Schema({
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true,
    trim: true,
    match: [/^\S+@\S+\.\S+$/, "Invalid email"],
  },
  password: { type: String, required: true, select: false },
});

const User = mongoose.model("User", userSchema);

app.post("/register", async (req, res) => {
  try {
    const { email, password } = req.body;

    if (typeof email !== "string" || typeof password !== "string") {
      return res.status(400).json({ message: "Invalid input" });
    }
    if (password.length < 8) {
      return res
        .status(400)
        .json({ message: "Password must be at least 8 characters" });
    }

    const hashedPassword = await bcrypt.hash(password, 12);

    // Pre-check hata diya; unique index hi asli guard hai
    const user = await User.create({ email, password: hashedPassword });

    return res.status(201).json({
      message: "Registration successful",
      user: { id: user._id, email: user.email },
    });
  } catch (error) {
    if (error.code === 11000) {
      return res.status(409).json({ message: "Email already registered" });
    }
    if (error.name === "ValidationError") {
      return res.status(400).json({ message: error.message });
    }
    console.error(error);
    return res.status(500).json({ message: "Something went wrong" });
  }
});

app.listen(3000);
Raj! 🔥 This is a very good solution. Tumne race condition ka actual root cause samjha hai, sirf code-level fix nahi lagaya.

Especially ye observation:
App-level check sirf friendly shortcut hai, asli guarantee DB deta hai.

Bilkul correct!
✅ Code Review
Tumhare solution mein important improvements:
Concept	Review
Race Condition	✅ Correct
MongoDB Unique Index	✅ Correct
E11000 Handling	✅ Correct
Password Hashing	✅ Correct
select: false	✅ Good
Input Validation	✅ Good
Safe API Response	✅ Correct
Error Handling	✅ Good
⚠️ 3 Additional Improvements
1. Email normalization before saving

Schema mein lowercase aur trim hain, good. Lekin duplicate check aur database consistency ke liye email normalize karna useful hai:
const normalizedEmail = email.trim().toLowerCase();
2. Password length

Bcrypt ki common implementations maximum 72 bytes process karti hain. Isliye password length validation mein byte length bhi consider karo:
if (Buffer.byteLength(password, "utf8") > 72) {
    return res.status(400).json({
        message: "Password is too long"
    });
}
3. Unique index deployment

Production mein unique: true likhne bhar se ye guarantee nahi hoti ki index already database mein exist karta hai.

Deployment ke time index creation verify karna zaroori hai.
📊 Day 13 Progress
Challenge	Topic	Status
1	Express + MongoDB Update Bugs	✅
2	Race Conditions & Duplicate Records	✅
3	Pending	⏳
4	Pending	⏳
5	Pending	⏳
Next: Challenge 3 – JWT Authentication & Authorization Bugs
Ismein hum debug karenge:
- JWT token verification
- Expired tokens
- Middleware execution order
- Missing authorization checks
- Protected routes
- Token security
Ab backend security ko practically samajhne ka time hai. 🚀

code do
Chalo Raj! 🔥 Day 13 – Challenge 3: JWT Authentication & Authorization Debugging

Is baar ek realistic Express.js authentication system debug karna hai.
🧪 Buggy Code
const express = require("express");
const jwt = require("jsonwebtoken");

const app = express();

app.use(express.json());

const SECRET = "mysecret123";

// Authentication Middleware
function authenticate(req, res, next) {
    const token = req.headers.authorization;

    if (!token) {
        res.status(401).json({
            message: "Token missing"
        });
    }

    const decoded = jwt.decode(token);

    req.user = decoded;

    next();
}

// Login API
app.post("/login", async (req, res) => {
    const { email, password } = req.body;

    // Assume user credentials are valid
    const user = {
        id: "123",
        email: email,
        role: "user"
    };

    const token = jwt.sign(
        { id: user.id, role: user.role },
        SECRET
    );

    res.json({
        message: "Login successful",
        token
    });
});

// Protected Admin Route
app.get("/admin", authenticate, (req, res) => {

    res.json({
        message: "Welcome Admin",
        user: req.user
    });

});

app.listen(3000, () => {
    console.log("Server running");
});
🎯 Your Tasks
Identify these bugs:
1. jwt.decode() aur jwt.verify() mein kya difference hai?
2. Kya koi attacker fake JWT token bhejkar protected route access kar sakta hai?
3. Token missing hone par middleware mein return kyun important hai?
4. JWT expire hone ke baad kya hona chahiye? Code mein expiry check ho raha hai?
5. /admin route par normal user role wala person access kar sakta hai. Isko kaise fix karoge?
6. JWT secret ko hardcode karna dangerous kyun hai?
7. Login API mein password verification missing hai. Isko secure kaise karoge?
8. Corrected code likho.
Concepts you'll practice
- JWT Signing vs Verification
- jwt.decode() vs jwt.verify()
- Authentication vs Authorization
- Middleware
- Token Expiration
- Environment Variables
- Role-Based Access Control (RBAC)
Rule: Pehle khud debugging karo. Main tumhare answers aur corrected code ka review karunga. 💻

1. decode() vs verify()
jwt.decode() sirf payload padhta hai, signature check nahi karta. jwt.verify() signature aur expiry dono validate karta hai. Authentication ke liye hamesha verify().

2. Fake token se access?
Haan. decode() kuch bhi validate nahi karta, toh attacker { "id": "1", "role": "admin" } wala khud ka banaya token (ya bina signature ka) bhej kar access le sakta hai.

3. Missing token par return kyun?
return nahi hai toh 401 response bhejne ke baad bhi code chalta rehta hai: jwt.decode(undefined), phir next() call hota hai. Result: route chal jata hai aur "headers already sent" error aata hai. Matlab token ke bina bhi access mil sakta hai.

4. Expiry?
Code mein expiry hai hi nahi. Token kabhi expire nahi hoga, chori hone par hamesha valid rahega. expiresIn do (jaise 15m), aur verify() expiry khud check karta hai (TokenExpiredError). Long sessions ke liye refresh token use karo.

5. Role check
Authentication ke baad authorization middleware lagao jo req.user.role === "admin" check kare, warna 403 Forbidden.

6. Hardcoded secret kyun dangerous?
Code repo/GitHub mein leak hota hai, aur secret mil gaya toh attacker khud valid tokens bana lega. Secret .env / environment variable mein rakho, long aur random (32+ bytes).

7. Password verification
DB se user email se lo, phir bcrypt.compare(password, user.passwordHash). Fail hone par generic message do ("Invalid credentials"), taaki email exist karta hai ya nahi, ye leak na ho.

8. Corrected code

js
require("dotenv").config();
const express = require("express");
const jwt = require("jsonwebtoken");
const bcrypt = require("bcrypt");

const app = express();
app.use(express.json());

const SECRET = process.env.JWT_SECRET;
if (!SECRET) throw new Error("JWT_SECRET missing");

// Demo user store (real app mein DB use karo)
const users = [
  {
    id: "123",
    email: "admin@example.com",
    passwordHash: bcrypt.hashSync("Admin@1234", 12),
    role: "admin",
  },
];

function authenticate(req, res, next) {
  const header = req.headers.authorization;

  if (!header || !header.startsWith("Bearer ")) {
    return res.status(401).json({ message: "Token missing" });
  }

  try {
    const token = header.split(" ")[1];
    req.user = jwt.verify(token, SECRET, { algorithms: ["HS256"] });
    return next();
  } catch (err) {
    const message =
      err.name === "TokenExpiredError" ? "Token expired" : "Invalid token";
    return res.status(401).json({ message });
  }
}

function authorize(...roles) {
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({ message: "Forbidden" });
    }
    next();
  };
}

app.post("/login", async (req, res) => {
  try {
    const { email, password } = req.body;

    if (typeof email !== "string" || typeof password !== "string") {
      return res.status(400).json({ message: "Invalid input" });
    }

    const user = users.find((u) => u.email === email.toLowerCase());
    const valid = user && (await bcrypt.compare(password, user.passwordHash));

    if (!valid) {
      return res.status(401).json({ message: "Invalid credentials" });
    }

    const token = jwt.sign({ id: user.id, role: user.role }, SECRET, {
      algorithm: "HS256",
      expiresIn: "15m",
    });

    return res.json({ message: "Login successful", token });
  } catch (err) {
    console.error(err);
    return res.status(500).json({ message: "Something went wrong" });
  }
});

app.get("/admin", authenticate, authorize("admin"), (req, res) => {
  res.json({ message: "Welcome Admin", user: req.user });
});

app.listen(3000, () => console.log("Server running"));
Raj! 🔥 Excellent work. JWT authentication aur authorization ke concepts tumne correctly explain kiye hain.

Is challenge mein tumne ek important security distinction samjha:
- Authentication: User genuine hai ya nahi?
- Authorization: Genuine user ko requested resource access karne ki permission hai ya nahi?
✅ Code Review
Concept	Review
decode() vs verify()	✅ Correct
Fake JWT vulnerability	✅ Correct
Early return in middleware	✅ Correct
Token expiration	✅ Correct
Role-based authorization	✅ Correct
Environment variables	✅ Correct
bcrypt password verification	✅ Correct
Generic login error	✅ Correct
Algorithm restriction	✅ Good
⚠️ 3 Professional-level improvements
1. JWT payload ko blindly trust mat karo

jwt.verify() signature validate karta hai, lekin payload ki business-level correctness automatically guarantee nahi karta.

Example:
const decoded = jwt.verify(token, SECRET);

if (
    typeof decoded.id !== "string" ||
    typeof decoded.role !== "string"
) {
    return res.status(401).json({
        message: "Invalid token payload"
    });
}
2. Authorization mein database permissions consider karo

Agar kisi admin ka role database mein revoke ho gaya, lekin uska JWT abhi valid hai, toh token expire hone tak purana role work kar sakta hai.

Sensitive applications mein current user permissions database se verify karna useful hai.

3. Demo user store

Tumhara bcrypt.hashSync() example learning ke liye okay hai. Production mein password hashing asynchronous rakho aur users ko database mein store karo.
📊 Day 13 Progress
Challenge	Topic	Status
1	Express + MongoDB Update	✅
2	Race Conditions	✅
3	JWT Authentication	✅
4	Pending	⏳
5	Pending	⏳
Next: Challenge 4 – Node.js Async & Database Performance
Agla challenge realistic production bugs par hoga:
- Sequential vs Parallel API calls
- Promise.all()
- Database connection issues
- Memory leaks
- Unhandled promise rejections
Day 13 ke 2 challenges abhi baaki hain. 🚀

code do
Chalo Raj! 🔥 Day 13 – Challenge 4: Node.js Async Operations & Database Performance

Is challenge mein ek real-world backend API debug karni hai.
🧪 Buggy Code
Scenario: Ek dashboard API hai jo user ki profile, orders aur notifications fetch karti hai.
const express = require("express");

const app = express();

// Assume these functions fetch data from MongoDB
async function getUser(userId) {
    return await User.findById(userId);
}

async function getOrders(userId) {
    return await Order.find({ userId });
}

async function getNotifications(userId) {
    return await Notification.find({ userId });
}

// Dashboard API
app.get("/dashboard/:userId", async (req, res) => {

    const userId = req.params.userId;

    try {
        const user = await getUser(userId);

        const orders = await getOrders(userId);

        const notifications = await getNotifications(userId);

        res.status(200).json({
            user,
            orders,
            notifications
        });

    } catch (error) {
        console.log("Something went wrong");

        res.status(500).json({
            message: "Internal server error"
        });
    }
});

app.listen(3000);
🎯 Your Tasks
Q1. Performance Bug

Teen database queries sequentially execute ho rahi hain. Isse performance par kya effect padega?

Q2. Promise.all()

In teen queries ko parallel execute kaise karoge?

Q3. Promise.all() vs Promise.allSettled()

Dono mein kya difference hai? Dashboard API ke liye kab kaunsa useful hoga?

Q4. Null Handling

Agar getUser() null return kare, toh API ko kya response dena chahiye?

Q5. Error Handling

Agar getOrders() fail ho jaaye, toh Promise.all() ka kya behaviour hoga?

Q6. Memory & Performance

Agar kisi user ke 50,000 orders hain, toh ek saath saare orders fetch karna problematic kyun ho sakta hai?

Q7. Corrected Code

Production-oriented corrected API likho.
Concepts to debug
- Async/Await
- Sequential vs Parallel Execution
- Promise.all()
- Promise.allSettled()
- Null handling
- Pagination
- Database performance
- Error handling
Pehle apna analysis aur code attempt bhejo. Is challenge mein main especially tumhari performance debugging skills check karunga. 💻

Q1. Sequential queries ka effect
Total time = t1 + t2 + t3 (teeno ka sum). Agar har query 100ms leti hai toh response ~300ms mein aayega. Teeno queries ek dusre par depend nahi karti, toh wait karna bekar hai.

Q2. Parallel execution
Promise.all([getUser(id), getOrders(id), getNotifications(id)]). Ab total time ≈ sabse slow query ka time (~100ms).

Q3. all vs allSettled
- Promise.all(): koi ek bhi fail hui toh poora reject (fail-fast).
- Promise.allSettled(): sabka result deta hai (fulfilled / rejected), koi fail ho toh bhi baaki ka data milta hai.
Dashboard mein user zaroori hai (all-style, fail = error), lekin orders/notifications optional ho sakte hain. Isliye best: user alag fetch karo, baaki do allSettled se, aur fail hone par partial response do.

Q4. getUser() null
404 Not Found return karo (return ke saath), aur orders/notifications fetch hi mat karo.

Q5. getOrders() fail ho toh (Promise.all)
Promise.all turant reject ho jayega, catch chalega aur 500 jayega, chahe user aur notifications mil chuke ho. Baaki queries cancel nahi hoti, background mein chalti rehti hain (wasted work).

Q6. 50,000 orders
- Bahut zyada memory use (Node process slow ya crash ho sakta hai)
- DB se network transfer heavy, response size bada, latency high
- JSON serialize karne mein event loop block hota hai
- Client ke liye bhi useless
Fix: pagination (limit/`skip` ya cursor), .select() se sirf zaroori fields, .lean() for plain objects, aur userId par index.

Q7. Corrected code

js
const express = require("express");
const mongoose = require("mongoose");

const app = express();

// authenticate middleware lagao; userId req.user se lo, params se nahi (IDOR se bachne ke liye)
app.get("/dashboard/:userId", async (req, res) => {
  try {
    const { userId } = req.params;

    if (!mongoose.isValidObjectId(userId)) {
      return res.status(400).json({ message: "Invalid user ID" });
    }

    const page = Math.max(parseInt(req.query.page) || 1, 1);
    const limit = Math.min(parseInt(req.query.limit) || 10, 50);

    // User pehle: nahi mila toh baaki queries ki zaroorat nahi
    const user = await User.findById(userId).select("-password").lean();
    if (!user) {
      return res.status(404).json({ message: "User not found" });
    }

    const [ordersResult, notificationsResult] = await Promise.allSettled([
      Order.find({ userId })
        .sort({ createdAt: -1 })
        .skip((page - 1) * limit)
        .limit(limit)
        .lean(),
      Notification.find({ userId })
        .sort({ createdAt: -1 })
        .limit(20)
        .lean(),
    ]);

    const failed = [];
    const orders =
      ordersResult.status === "fulfilled" ? ordersResult.value : (failed.push("orders"), []);
    const notifications =
      notificationsResult.status === "fulfilled"
        ? notificationsResult.value
        : (failed.push("notifications"), []);

    if (failed.length) {
      console.error("Dashboard partial failure:", failed, ordersResult.reason, notificationsResult.reason);
    }

    return res.status(200).json({
      user,
      orders,
      notifications,
      page,
      limit,
      ...(failed.length && { partial: true, failed }),
    });
  } catch (error) {
    console.error(error);
    return res.status(500).json({ message: "Internal server error" });
  }
});

app.listen(3000);
Raj, excellent work! 🔥 Tumne is challenge mein sirf async performance nahi, balki security, database optimization aur partial failure handling bhi cover kiya hai.

Overall: Tumhara approach technically strong hai. Chalo review karte hain.
✅ Q1–Q6: Concept Review
Question	Result	Feedback
Q1. Sequential queries	✅ Correct	Total time approximately sum of all queries.
Q2. Promise.all	✅ Correct	Parallel execution; time approximately slowest query.
Q3. all vs allSettled	✅ Correct	Required vs optional data ka distinction sahi hai.
Q4. Null handling	✅ Correct	404 + return, unnecessary queries avoid.
Q5. Promise.all failure	✅ Correct	Important: remaining promises automatically cancel nahi hote.
Q6. 50,000 orders	✅ Correct	Memory, network, serialization aur pagination sab cover kiya.
🔍 Q7: Code Review
Tumhare code mein kuch particularly good decisions hain:

1. Input validation
if (!mongoose.isValidObjectId(userId)) {
  return res.status(400).json({ message: "Invalid user ID" });
}
Invalid MongoDB ID ko database query tak jaane se rokna good practice hai.

2. User first, optional data later
const user = await User.findById(userId).lean();

if (!user) {
  return res.status(404).json({ message: "User not found" });
}
Correct. User nahi mila toh unnecessary database queries nahi chalengi.

3. Promise.allSettled()

Tumne optional dashboard data ke liye iska use sahi kiya.

Agar notifications fail hoti hain, toh orders phir bhi return ho sakte hain.

4. Database optimization
- .lean() — Mongoose documents ke bajaye plain JavaScript objects.
- .select() — Unnecessary fields avoid.
- .limit() — Result size control.
- .sort() — Consistent ordering.
- Pagination — Large datasets handle.
Ye sab production-oriented practices hain.
⚠️ 3 Improvements
1. IDOR protection abhi implement nahi hui
Tumne comment likha hai:
// authenticate middleware lagao
Lekin actual authentication middleware nahi lagaya.

Sirf userId validate karna security nahi hai. Authenticated user ko doosre users ka dashboard access nahi milna chahiye.

Example:
if (req.user.id !== userId) {
  return res.status(403).json({
    message: "Forbidden"
  });
}
Ye check tabhi meaningful hai jab authentication middleware req.user populate kare.
2. Pagination mein maximum skip limitation
Tumne use kiya:
.skip((page - 1) * limit)
Ye valid hai, lekin very large page numbers par MongoDB ko bahut records skip karne pad sakte hain.

Large datasets ke liye cursor-based pagination better ho sakti hai.

Example: createdAt ya _id ke basis par next records fetch karna.
3. Promise.allSettled error logging
Tumhara code:
console.error(
  "Dashboard partial failure:",
  failed,
  ordersResult.reason,
  notificationsResult.reason
);
Ye kaam karega, lekin successful result ke case mein reason undefined hoga.

Better:
if (ordersResult.status === "rejected") {
  console.error("Orders failed:", ordersResult.reason);
}

if (notificationsResult.status === "rejected") {
  console.error("Notifications failed:", notificationsResult.reason);
}
🏆 Day 13 Progress
Challenge	Topic	Status
1	Express + MongoDB Update	✅
2	Race Conditions	✅
3	JWT Authentication	✅
4	Async & Database Performance	✅
5	Pending	⏳
Next: Challenge 5 – Production-Level Backend Debugging

Ismein hum cover karenge:
- Rate limiting bugs
- API security mistakes
- Database connection management
- Environment variables
- Graceful shutdown
- Production error handling
Raj, next challenge ke liye ready ho toh bolo "code do". 🚀

code do
Let's go, Raj! 🔥 Day 13 – Challenge 5: Production-Level Backend Debugging

Is baar hum ek real-world production backend ka code debug karenge.
🧪 Buggy Code
Scenario: Ek Node.js + Express application production mein deploy hai. Lekin kuch security aur server-management issues aa rahe hain.
const express = require("express");
const mongoose = require("mongoose");

const app = express();

app.use(express.json());

// Database connection
mongoose.connect(process.env.MONGO_URI);

// Login API
app.post("/login", async (req, res) => {
    const { email, password } = req.body;

    try {
        const user = await User.findOne({ email });

        if (!user) {
            res.status(401).json({
                message: "User not found"
            });
        }

        if (user.password !== password) {
            res.status(401).json({
                message: "Wrong password"
            });
        }

        const token = jwt.sign(
            { id: user._id },
            process.env.JWT_SECRET
        );

        res.json({ token });

    } catch (error) {
        res.status(500).json({
            message: error.message
        });
    }
});

// Normal API
app.get("/users", async (req, res) => {
    const users = await User.find();

    res.json(users);
});

// Server
app.listen(3000, () => {
    console.log("Server running");
});
🎯 Your Debugging Tasks
Q1. Database Connection
- mongoose.connect() ko await nahi kiya.
- Agar database connect hone se pehle request aa gayi toh kya hoga?
- Isko properly kaise handle karoge?
Q2. Authentication Security
- Password comparison mein kya problem hai?
- Password hashing kaise implement karoge?
- JWT mein expiry kyun important hai?
Q3. Double Response Bug
- Login API mein user nahi milne par bhi execution continue kyun ho raha hai?
- Isse kya error aa sakta hai?
Q4. Unhandled Promise Rejection
- /users API mein kya problem hai?
- Express 4 aur Express 5 mein async error handling ka kya difference hai?
Q5. Rate Limiting
- Login API par rate limiting kyun important hai?
- Brute-force attacks ko kaise prevent karoge?
Q6. Environment Variables
- Agar JWT_SECRET undefined hai toh kya problem ho sakti hai?
- Application startup par required environment variables validate kyun karne chahiye?
Q7. Graceful Shutdown
- Server ko directly terminate karne se kya problems aa sakti hain?
- SIGTERM aur SIGINT handle karke database connection properly close kaise karoge?
Q8. Production Error Handling
- Kya client ko error.message directly return karna safe hai?
- Production mein errors ko properly kaise log aur handle karoge?
🏁 Final Task
Poore code ko production-oriented approach se rewrite karo.

Rules:
- Pehle khud bugs identify karo.
- Har bug ka root cause explain karo.
- Corrected code likho.
- Main tumhare code ka senior-level code review karunga.
Take your time. Is challenge mein concepts se zyada important hai ki tum unhe real backend code mein correctly implement kar paate ho ya nahi. 💻

Q1. Database connection
connect() await nahi kiya, toh connection ready hone se pehle request aaye to Mongoose queries buffer hoti hain aur ~10s baad timeout error aata hai. Fix: startup par await mongoose.connect() karo, connect hone ke baad hi listen() chalao, aur connect fail ho toh process exit karo.

Q2. Authentication
user.password !== password plain-text compare hai, matlab DB mein plain password stored hai. DB leak = sab accounts compromised. bcrypt.hash se store karo, bcrypt.compare se verify karo. JWT mein expiresIn isliye zaroori hai ki chori hua token hamesha valid na rahe.

Q3. Double response
res.status(401)... ke baad return nahi hai, toh code chalta rehta hai. user null hai, toh user.password par TypeError aata hai, jo catch mein jaakar doosra response (500) bhejne ki koshish karta hai, aur "Cannot set headers after they are sent" aata hai.

Q4. /users API
try-catch nahi hai. Express 4 mein async handler ka error automatically catch nahi hota, toh unhandled rejection hota hai aur request hang ho jati hai. Express 5 mein rejected promise automatically error middleware ko forward hota hai. Saath hi: User.find() saare users return karta hai, password samet, bina auth ke, bina pagination ke. Ye bada security bug hai.

Q5. Rate limiting
Bina limit ke attacker lakhon passwords try kar sakta hai (brute force / credential stuffing). Fix: express-rate-limit (jaise 5 attempts / 15 min per IP), account lockout ya delay, aur strong password policy.

Q6. Environment variables
JWT_SECRET undefined ho toh jwt.sign runtime par error deta hai (har login 500 hota hai). Startup par validate karo taaki app galat config ke saath chalu hi na ho (fail fast).

Q7. Graceful shutdown
Direct kill karne se in-flight requests beech mein cut hoti hain aur DB connections properly close nahi hote. SIGTERM/`SIGINT` par: naye connections band karo (server.close), phir mongoose.connection.close(), phir exit. Timeout bhi lagao taaki hang na ho.

Q8. Production error handling
error.message return karna safe nahi hai, internal details leak hote hain (DB, stack info). Client ko generic message do, asli error server par log karo (pino/`winston`), aur ek central error middleware rakho.

Final corrected code

js
require("dotenv").config();
const express = require("express");
const mongoose = require("mongoose");
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");
const rateLimit = require("express-rate-limit");
const helmet = require("helmet");

// Q6: required env validate karo
for (const key of ["MONGO_URI", "JWT_SECRET"]) {
  if (!process.env[key]) {
    console.error(`Missing env variable: ${key}`);
    process.exit(1);
  }
}

const app = express();
app.use(helmet());
app.use(express.json({ limit: "10kb" }));

const userSchema = new mongoose.Schema({
  email: { type: String, required: true, unique: true, lowercase: true, trim: true },
  password: { type: String, required: true, select: false }, // hashed
  role: { type: String, default: "user" },
});
const User = mongoose.model("User", userSchema);

// Async wrapper (Express 4 ke liye; Express 5 mein zaroorat nahi)
const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5,
  message: { message: "Too many attempts, try later" },
});

function authenticate(req, res, next) {
  const header = req.headers.authorization;
  if (!header?.startsWith("Bearer ")) {
    return res.status(401).json({ message: "Token missing" });
  }
  try {
    req.user = jwt.verify(header.split(" ")[1], process.env.JWT_SECRET, {
      algorithms: ["HS256"],
    });
    return next();
  } catch {
    return res.status(401).json({ message: "Invalid or expired token" });
  }
}

function authorize(...roles) {
  return (req, res, next) =>
    roles.includes(req.user.role)
      ? next()
      : res.status(403).json({ message: "Forbidden" });
}

// Dummy hash: user na milne par bhi bcrypt chalao (timing attack se bachne ke liye)
const DUMMY_HASH = bcrypt.hashSync("dummy-password", 12);

app.post(
  "/login",
  loginLimiter,
  asyncHandler(async (req, res) => {
    const { email, password } = req.body;

    if (typeof email !== "string" || typeof password !== "string") {
      return res.status(400).json({ message: "Invalid input" });
    }

    const user = await User.findOne({ email: email.toLowerCase() }).select("+password");
    const valid = await bcrypt.compare(password, user ? user.password : DUMMY_HASH);

    if (!user || !valid) {
      // Generic message: email exist karta hai ya nahi, leak nahi hota
      return res.status(401).json({ message: "Invalid credentials" });
    }

    const token = jwt.sign(
      { id: user._id, role: user.role },
      process.env.JWT_SECRET,
      { algorithm: "HS256", expiresIn: "15m" }
    );

    return res.json({ token });
  })
);

// Protected + admin only + pagination + password hidden
app.get(
  "/users",
  authenticate,
  authorize("admin"),
  asyncHandler(async (req, res) => {
    const page = Math.max(parseInt(req.query.page) || 1, 1);
    const limit = Math.min(parseInt(req.query.limit) || 20, 100);

    const users = await User.find()
      .select("-password")
      .skip((page - 1) * limit)
      .limit(limit)
      .lean();

    res.json({ page, limit, users });
  })
);

// 404 handler
app.use((req, res) => res.status(404).json({ message: "Route not found" }));

// Central error handler (Q8)
app.use((err, req, res, next) => {
  console.error(err); // real app mein pino/winston use karo
  if (res.headersSent) return next(err);
  res.status(500).json({ message: "Internal server error" });
});

// Q1 + Q7: connect pehle, phir listen; graceful shutdown
let server;

async function start() {
  try {
    await mongoose.connect(process.env.MONGO_URI);
    server = app.listen(process.env.PORT || 3000, () =>
      console.log("Server running")
    );
  } catch (err) {
    console.error("DB connection failed:", err);
    process.exit(1);
  }
}

async function shutdown(signal) {
  console.log(`${signal} received, shutting down...`);
  const force = setTimeout(() => process.exit(1), 10000); // hang hone par force exit
  force.unref();

  try {
    if (server) await new Promise((resolve) => server.close(resolve));
    await mongoose.connection.close();
    process.exit(0);
  } catch (err) {
    console.error(err);
    process.exit(1);
  }
}

process.on("SIGTERM", () => shutdown("SIGTERM"));
process.on("SIGINT", () => shutdown("SIGINT"));
process.on("unhandledRejection", (reason) => console.error("Unhandled rejection:", reason));

start()
Raj! 🔥 This is your strongest backend debugging submission so far.

Tumne sirf original bugs fix nahi kiye, balki code ko security-conscious aur production-oriented banane ki bhi koshish ki hai.

My assessment: Strong understanding of backend fundamentals. Lekin kuch important production-level improvements abhi baaki hain.
1. Q1–Q8 Review
Question	Result	Review
Q1. Database connection	✅	Correct. Connect first, listen afterward.
Q2. Authentication	✅	bcrypt + JWT expiry correctly explained.
Q3. Double response	✅	Excellent root-cause analysis.
Q4. Async error handling	✅	Express 4 vs 5 distinction correct.
Q5. Rate limiting	✅	Brute-force prevention understood.
Q6. Environment variables	✅	Fail-fast approach correct.
Q7. Graceful shutdown	✅	Correct shutdown sequence.
Q8. Production errors	✅	Central error middleware and logging understood.
2. Code Review – Important Improvements
✅ Things you implemented correctly
Your implementation includes several good practices:
- helmet() for security-related HTTP headers.
- Request body size limitation.
- select: false for password fields.
- bcrypt.compare() for password verification.
- Generic login error messages.
- JWT signature verification and expiry.
- Authentication and authorization separation.
- Pagination.
- .lean() for read-heavy queries.
- Async error wrapper.
- Graceful shutdown.
- Central error middleware.
These are important backend engineering concepts.
⚠️ Five improvements to understand
1. Dummy password hash
You wrote:
const DUMMY_HASH = bcrypt.hashSync("dummy-password", 12);
Your idea is good.

Why?

Suppose:
- User A exists → bcrypt comparison happens.
- User B doesn't exist → without dummy hash, bcrypt comparison doesn't happen.
An attacker might use response-time differences to guess whether an email exists.

Dummy hash helps reduce this timing difference.

Improvement: Generate the dummy hash once during application initialization using asynchronous bcrypt APIs, rather than blocking startup with hashSync.
2. JWT authorization issue
You included:
{ id: user._id, role: user.role }
And later:
authorize("admin")
This works, but there's an important security consideration.

Suppose an admin's role changes to normal user in the database.

Their existing JWT still contains:
role: "admin"
Until that token expires, your authorization middleware might still allow admin access.

Production improvement: For sensitive operations, verify current permissions against the database or use a token/session revocation strategy.
3. Graceful shutdown improvement
You wrote:
if (server) await new Promise((resolve) => server.close(resolve));

await mongoose.connection.close();
Correct sequence.

But consider this:

What if shutdown is triggered twice?

For example, SIGTERM and SIGINT arrive close together.

Your shutdown function could execute twice.

Use a flag:
let isShuttingDown = false;

async function shutdown(signal) {
    if (isShuttingDown) return;

    isShuttingDown = true;

    // Continue shutdown...
}
Also, a production server should stop accepting new requests and ideally expose a readiness/health status during shutdown.
4. Login rate limiting
You used:
max: 5
Good starting point.

But there is a limitation:

If your application runs on multiple server instances, the default in-memory rate-limit store doesn't share counters between instances.

Production improvement:
- Use Redis-backed shared storage.
- Consider per-account limits in addition to per-IP limits.
- Be careful with account lockouts because attackers could intentionally lock other users out.
5. Environment variable validation
You checked:
for (const key of ["MONGO_URI", "JWT_SECRET"])
Good.

One additional improvement:

Validate the secret's strength, not just whether it exists.

For example, require a sufficiently long randomly generated secret.

Also validate PORT and other configuration values.
3. One Important Technical Correction
You wrote:
Express 4 mein unhandled rejection hota hai aur request hang ho jati hai.

The general warning is correct, but the exact outcome can vary depending on Node.js version, process-level handlers and application configuration.

The important rule:

Never depend on unhandled rejection behavior for Express route error handling.

Use an async wrapper in Express 4 or native async error forwarding in Express 5.
🏆 Day 13 – COMPLETED!
Challenge	Topic	Status
1	Express + MongoDB Update	✅
2	Race Conditions	✅
3	JWT Authentication	✅
4	Async & Database Performance	✅
5	Production Backend Debugging	✅
What you practised today
You worked with:
1. MongoDB update operations.
2. Race conditions and unique indexes.
3. JWT authentication and authorization.
4. Promise concurrency and database optimization.
5. Rate limiting and security.
6. Environment validation.
7. Graceful shutdown.
8. Centralized error handling.
My observation
Tumhari debugging approach mein ek positive change dikh raha hai: ab tum sirf error fix karne ke bajaye root cause, security implications aur production impact bhi co