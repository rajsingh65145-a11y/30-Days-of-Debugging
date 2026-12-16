Let's go, Raj! 🔥 Welcome to Day 14 – Full-Stack Integration Debugging.

Aaj hum frontend (React + TypeScript) aur backend (Node.js + Express + MongoDB) ke beech hone wale real-world integration bugs debug karenge.
🎯 Today's Learning Goals
Challenge	Topic
1	Frontend–Backend API Integration
2	CORS & Authentication
3	API Response & TypeScript Mismatch
4	Token Management & Protected Routes
5	Full-Stack Error Handling
Rules
- Main buggy code dunga.
- Tum root cause identify karoge.
- Pehle khud solution attempt karoge.
- Main senior developer ki tarah code review karunga.
- Hints aur solutions tabhi milenge jab tum maangoge.
Day 14 – Challenge 1
Topic: React + TypeScript + Express API Integration

Scenario:

Tum ek user management application bana rahe ho.
- Frontend: React + TypeScript
- Backend: Node.js + Express
- API: GET /api/users
Lekin frontend par users display nahi ho rahe.

Challenge 1 ka buggy code chahiye toh bolo: code do. 💻
code do
Chalo Raj! 🔥
Day 14 – Challenge 1
React + TypeScript + Express API Integration
Scenario: Tum ek User Management Dashboard bana rahe ho.
- Frontend: React + TypeScript
- Backend: Node.js + Express
- Database: MongoDB
- API: GET /api/users
Problem: Backend API successfully users return kar rahi hai, lekin frontend par users display nahi ho rahe.
1. Backend Code (Express)
const express = require("express");
const mongoose = require("mongoose");

const app = express();

const User = mongoose.model(
  "User",
  new mongoose.Schema({
    name: String,
    email: String,
    age: Number
  })
);

app.get("/api/users", async (req, res) => {
  try {
    const users = await User.find();

    res.status(200).json({
      success: true,
      users
    });

  } catch (error) {
    res.status(500).json({
      message: "Something went wrong"
    });
  }
});

app.listen(5000, () => {
  console.log("Backend running on port 5000");
});
2. Frontend Code (React + TypeScript)
App.tsx
import { useEffect, useState } from "react";

interface User {
  id: number;
  name: string;
  email: string;
  age: number;
}

function App() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    fetch("http://localhost:3000/api/users")
      .then((res) => res.json())
      .then((data) => {
        setUsers(data);
        setLoading(false);
      })
      .catch((err) => {
        setError(err.message);
        setLoading(false);
      });
  }, []);

  if (loading) {
    return <h2>Loading users...</h2>;
  }

  if (error) {
    return <h2>{error}</h2>;
  }

  return (
    <div>
      <h1>User Management</h1>

      {users.map((user) => (
        <div key={user.id}>
          <h3>{user.name}</h3>
          <p>{user.email}</p>
          <p>{user.age}</p>
        </div>
      ))}
    </div>
  );
}

export default App;
🎯 Your Debugging Tasks
Find at least 7 potential bugs or problems.

Q1. API URL: Backend port 5000 par hai, lekin frontend kis port par request bhej raha hai? Kya problem hogi?

Q2. API Response: Backend kya return kar raha hai? Frontend setUsers(data) mein kya store kar raha hai? Dono match karte hain?

Q3. HTTP Error Handling: Agar backend 404 ya 500 return kare, toh kya fetch() automatically catch block mein jayega?

Q4. TypeScript Interface: Backend MongoDB _id return karta hai, lekin frontend interface mein id defined hai. Kya issue ho sakta hai?

Q5. Loading State: Agar API se response milta hai lekin HTTP status 500 hai, toh loading state ka kya hoga?

Q6. React Cleanup: Agar component API response aane se pehle unmount ho jaaye, toh kya problem ho sakti hai?

Q7. CORS: Agar frontend aur backend different origins par hain, toh browser request block kyun kar sakta hai?

Q8. Final Fix: Backend aur frontend dono ka corrected code likho.
Important Rule
Abhi solution mat dekho. Pehle khud debugging karo.

Har bug ke liye:
1. Root cause explain karo.
2. Browser ya terminal mein expected behaviour batao.
3. Corrected code likho.
Let's see how you debug a full-stack application! 🚀
Q1. API URL
Backend port 5000 par chal raha hai, lekin frontend 3000 par request bhej raha hai (http://localhost:3000/api/users). Port 3000 par ya to kuch chal hi nahi raha, ya wo React dev server hai. Result: Failed to fetch / connection refused, ya React ka HTML response aayega.

Fix: URL ko http://localhost:5000/api/users karo (better: env variable use karo).
Q2. API Response mismatch
Backend ye bhej raha hai:

json
{ "success": true, "users": [ ... ] }
Frontend setUsers(data) karta hai, yaani poora object state mein chala jaata hai, jabki state User[] honi chahiye. Phir users.map(...) crash karega: users.map is not a function.

Fix: setUsers(data.users).
Q3. HTTP error handling
Nahi. fetch() sirf network failure par reject hota hai (server down, DNS error, CORS block). 404 ya 500 par promise resolve hota hai, bas res.ok === false hota hai. Isliye catch block nahi chalega.

Fix: if (!res.ok) throw new Error(...) manually check karo.
Q4. _id vs id
MongoDB _id (ObjectId, jo JSON mein string ban jaata hai) return karta hai, id nahi. Interface mein id: number hai, to:
- user.id hamesha undefined hoga, to key={user.id} sab items ke liye same/undefined: React warning "unique key" aur rendering bugs.
- Type bhi galat hai: _id number nahi, string hai.
- TypeScript ye pakad nahi paayega kyunki res.json() any return karta hai.
Fix: interface mein _id: string rakho aur key={user._id} use karo.
Q5. Loading state on HTTP 500
500 par .json() chalega (backend {message: "..."} bhej raha hai), phir .then mein setUsers(data) ho jaayega aur setLoading(false) bhi. Matlab loading band ho jaayegi, error state set nahi hogi, aur UI galat data (error object) ko users samajh kar crash karegi ya khaali dikhegi. User ko pata hi nahi chalega ki server error tha.

Agar response JSON nahi hai to .json() throw karega aur catch mein jaayega. Sahi tareeka res.ok check + finally mein setLoading(false).
Q6. React cleanup / unmount
Agar response aane se pehle component unmount ho gaya, to setUsers / setLoading unmounted component par chalenge. Isse stale updates, memory leak jaisi situation, aur (React 17 ya purane versions mein) warning aati hai. React Strict Mode mein effect do baar chalta hai, to do requests jaati hain aur race condition ban sakti hai.

Fix: AbortController use karo aur cleanup function return karo.
Q7. CORS
Browser Same-Origin Policy lagata hai. localhost:3000 (frontend) aur localhost:5000 (backend) ke port alag hain, isliye origins alag hain. Backend Access-Control-Allow-Origin header nahi bhej raha, to browser response ko JS ke liye block kar deta hai (request server tak pahunch sakti hai, par response padhne nahi di jaati). Frontend mein TypeError: Failed to fetch dikhega.

Fix: backend par cors middleware lagao.
Extra bugs jo maine dhoondhe (Task: kam se kam 7)
8. MongoDB connect hi nahi hua. mongoose.connect(...) kahin nahi hai. User.find() buffer hoke 10 second baad timeout karega.
9. express.json() middleware missing hai. Abhi GET hai to chalega, par POST/PUT add karte hi body undefined aayegi.
10. Backend error response mein success: false nahi hai, aur actual error log nahi hota (console.error missing), debugging mushkil.
11. Hardcoded URL aur port dono jagah. Env variables use karne chahiye.
12. error state ka type: useState("") theek hai, par err.message ki jagah user-friendly message dikhana better hai. Saath hi error aur loading dono mein finally pattern use karna chahiye.
Q8. Final corrected code
Backend (server.js)
js
require("dotenv").config();
const express = require("express");
const mongoose = require("mongoose");
const cors = require("cors");

const app = express();

app.use(cors({ origin: process.env.CLIENT_URL || "http://localhost:5173" }));
app.use(express.json());

const userSchema = new mongoose.Schema({
  name: { type: String, required: true },
  email: { type: String, required: true },
  age: Number,
});

const User = mongoose.model("User", userSchema);

app.get("/api/users", async (req, res) => {
  try {
    const users = await User.find();
    res.status(200).json({ success: true, users });
  } catch (error) {
    console.error("Failed to fetch users:", error);
    res.status(500).json({
      success: false,
      message: "Something went wrong",
    });
  }
});

const PORT = process.env.PORT || 5000;

mongoose
  .connect(process.env.MONGO_URI || "mongodb://127.0.0.1:27017/mydb")
  .then(() => {
    console.log("MongoDB connected");
    app.listen(PORT, () => console.log(`Backend running on port ${PORT}`));
  })
  .catch((err) => {
    console.error("MongoDB connection failed:", err);
    process.exit(1);
  });
CLIENT_URL apne frontend ke actual origin par set karo (Vite ka default 5173, CRA ka 3000).

Frontend (App.tsx)
tsx
import { useEffect, useState } from "react";

interface User {
  _id: string;
  name: string;
  email: string;
  age: number;
}

interface UsersResponse {
  success: boolean;
  users: User[];
}

const API_URL = import.meta.env.VITE_API_URL ?? "http://localhost:5000";

function App() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    const controller = new AbortController();

    const fetchUsers = async () => {
      try {
        const res = await fetch(`${API_URL}/api/users`, {
          signal: controller.signal,
        });

        if (!res.ok) {
          throw new Error(`Request failed with status ${res.status}`);
        }

        const data: UsersResponse = await res.json();
        setUsers(data.users);
      } catch (err) {
        if (err instanceof DOMException && err.name === "AbortError") return;
        setError(err instanceof Error ? err.message : "Unknown error");
      } finally {
        if (!controller.signal.aborted) setLoading(false);
      }
    };

    fetchUsers();

    return () => controller.abort();
  }, []);

  if (loading) return <h2>Loading users...</h2>;
  if (error) return <h2>Error: {error}</h2>;
  if (users.length === 0) return <h2>No users found</h2>;

  return (
    <div>
      <h1>User Management</h1>
      {users.map((user) => (
        <div key={user._id}>
          <h3>{user.name}</h3>
          <p>{user.email}</p>
          <p>{user.age}</p>
        </div>
      ))}
    </div>
  );
}

export default App;
Raj! 🔥 Day 14 ka first challenge tumne kaafi achhe se solve kiya. Sabse important baat: tumne frontend aur backend ko independently nahi, balki ek complete request-response cycle ki tarah debug kiya.

Chalo senior developer code review karte hain.
1. Q1–Q7: Concept Review
Question	Result	Feedback
Q1. API URL	✅	Port mismatch correctly identified.
Q2. Response mismatch	✅	data vs data.users correctly identified.
Q3. HTTP errors	✅	fetch() behaviour correctly explained.
Q4. MongoDB _id	✅	Type mismatch and React key issue understood.
Q5. Loading state	✅	res.ok and finally correctly identified.
Q6. Cleanup	✅	AbortController correctly selected.
Q7. CORS	✅	Same-Origin Policy correctly explained.
7/7 concepts correctly understood.
2. Final Code Review
Tumhara backend implementation mostly correct hai.
✅ Good decisions
- MongoDB connection before app.listen().
- CORS middleware.
- Environment variables.
- Centralized API response structure.
- Error logging.
- Database connection failure handling.
⚠️ Backend improvement
Tumne ye likha:
app.use(cors({
  origin: process.env.CLIENT_URL || "http://localhost:5173"
}));
Good!

But remember, CORS is not authentication.

CORS browser-based cross-origin access control hai. Ye Postman, curl ya direct server-to-server requests ko secure nahi karta.

Authentication aur authorization separately implement karne honge.
3. Frontend Code Review
Tumhara frontend code bhi strong hai.
✅ AbortController
const controller = new AbortController();
return () => controller.abort();
Excellent.

Isse component unmount hone par pending fetch cancel ho sakti hai.
⚠️ Important TypeScript improvement
Tumne likha:
const data: UsersResponse = await res.json();
Ye compile-time type declaration hai, runtime validation nahi.

Agar backend galti se ye response bhej de:
{
  "success": true,
  "users": "hello"
}
To TypeScript automatically error nahi dega.

Production applications mein Zod jaise validation libraries se API responses validate kar sakte ho.
⚠️ One subtle issue: StrictMode
React development StrictMode mein effects ka setup → cleanup → setup cycle execute ho sakta hai.

Tumhara AbortController is situation ko correctly handle karta hai.

Lekin development mein Network tab par do requests dikh sakti hain. Ye necessarily production bug nahi hai.
4. Ek aur important observation
Tumne likha:
express.json() missing hai. GET chalega, POST/PUT mein body undefined aayegi.

Correct direction, lekin small clarification:

express.json() JSON request bodies parse karta hai. Agar request body JSON format mein nahi hai, toh uske liye appropriate parser chahiye.

Example: URL-encoded form data ke liye:
app.use(express.urlencoded({ extended: true }));
🏆 Day 14 Progress
Challenge	Topic	Status
1	API Integration	✅
2	CORS & Authentication	⏳
3	API Response & TypeScript	⏳
4	Token Management	⏳
5	Full-Stack Error Handling	⏳
Next Challenge: CORS & Authentication 🔐
Agli baar hum ek realistic login system debug karenge jisme:
- Frontend login successful dikha raha hai, lekin backend protected API 401 de raha hai.
- JWT token correctly generate ho raha hai, lekin request mein send nahi ho raha.
- CORS preflight request fail ho rahi hai.
- Authorization header missing hai.
- Authentication middleware mein bugs hain.
Raj, Challenge 1 complete! Next challenge ke liye bolo: code do. 🚀
code de
Chalo Raj! 🔥 Ab Day 14 ka Challenge 2 – CORS & Authentication Debugging shuru karte hain.
🧪 Scenario
Tum ek login application bana rahe ho.
- Frontend: React + TypeScript (localhost:5173)
- Backend: Node.js + Express (localhost:5000)
- Authentication: JWT
- Database: MongoDB
Problem:
1. Login successful ho raha hai.
2. JWT token generate bhi ho raha hai.
3. Lekin protected dashboard API 401 Unauthorized return kar rahi hai.
4. Browser console mein CORS error bhi aa raha hai.
1. Backend Code – server.js
const express = require("express");
const cors = require("cors");
const jwt = require("jsonwebtoken");

const app = express();

app.use(express.json());

app.use(cors({
    origin: "http://localhost:5173"
}));

const JWT_SECRET = process.env.JWT_SECRET;

// Login API
app.post("/api/login", async (req, res) => {
    const { email, password } = req.body;

    // Assume user is already validated
    const user = {
        id: "123",
        email: "test@gmail.com",
        role: "user"
    };

    if (email !== user.email || password !== "123456") {
        return res.status(401).json({
            message: "Invalid credentials"
        });
    }

    const token = jwt.sign(
        { id: user.id, role: user.role },
        JWT_SECRET
    );

    res.json({
        success: true,
        token
    });
});

// Authentication middleware
function authenticate(req, res, next) {
    const token = req.headers.authorization;

    if (!token) {
        res.status(401).json({
            message: "Token missing"
        });
    }

    try {
        const decoded = jwt.decode(token);

        req.user = decoded;

        next();

    } catch (error) {
        res.status(401).json({
            message: "Invalid token"
        });
    }
}

// Protected API
app.get("/api/dashboard", authenticate, (req, res) => {
    res.json({
        message: "Welcome to dashboard",
        user: req.user
    });
});

app.listen(5000, () => {
    console.log("Server running on port 5000");
});
2. Frontend Code – Login.tsx
import { useState } from "react";

function Login() {
    const [email, setEmail] = useState("");
    const [password, setPassword] = useState("");

    const handleLogin = async () => {
        try {
            const response = await fetch(
                "http://localhost:5000/api/login",
                {
                    method: "POST",
                    headers: {
                        "Content-Type": "application/json"
                    },
                    body: JSON.stringify({ email, password })
                }
            );

            const data = await response.json();

            if (data.success) {
                localStorage.setItem("token", data.token);

                console.log("Login successful");
            }

        } catch (error) {
            console.log(error);
        }
    };

    return (
        <div>
            <input
                type="email"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                placeholder="Email"
            />

            <input
                type="password"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                placeholder="Password"
            />

            <button onClick={handleLogin}>
                Login
            </button>
        </div>
    );
}

export default Login;
3. Frontend Code – Dashboard.tsx
import { useEffect, useState } from "react";

function Dashboard() {
    const [message, setMessage] = useState("");

    useEffect(() => {
        const token = localStorage.getItem("token");

        fetch("http://localhost:5000/api/dashboard", {
            headers: {
                "Content-Type": "application/json",
                "Authorization": token
            }
        })
        .then((res) => res.json())
        .then((data) => {
            setMessage(data.message);
        })
        .catch((error) => {
            console.log(error);
        });

    }, []);

    return <h1>{message || "Loading dashboard..."}</h1>;
}

export default Dashboard;
🎯 Your Debugging Tasks
Find at least 8 bugs or potential problems.
Question	Task
Q1	Backend mein CORS configuration mein kya missing hai?
Q2	JWT authentication middleware mein jwt.decode() ka use correct hai?
Q3	Authorization header mein token ka format kya hona chahiye?
Q4	Middleware mein 401 response ke baad return kyun necessary hai?
Q5	JWT token ki expiry aur signature verification kaise implement karoge?
Q6	Frontend mein login API ka HTTP error handling correct hai?
Q7	Dashboard API mein 401 response ko frontend properly handle kar raha hai?
Q8	localStorage mein JWT store karne ke security risks kya hain?
Q9	Dono frontend aur backend ka corrected code likho.
Important concepts
- CORS & Preflight Requests
- JWT Decode vs Verify
- Bearer Token Authentication
- Express Middleware
- HTTP 401 vs 403
- Token Expiration
- localStorage Security
- Protected API Requests
Ab tumhari baari, Raj! Pehle root causes identify karo, phir corrected code likho. Main tumhara detailed code review karunga. 💻
aage
Raj, Challenge 2 ka code abhi debug nahi hua hai. 😄

Pehle tum apna attempt bhejo:
- Q1–Q8 ke answers
- Backend ka corrected code
- Frontend ka corrected code
Main review karunga, mistakes explain karunga aur phir Day 14 – Challenge 3: API Response & TypeScript Mismatch par move karenge. 🚀
Bugs ki list (10 mile)
1. jwt.decode() use hua, jwt.verify() nahi. Decode signature check nahi karta, to koi bhi fake token bana ke andar aa sakta hai. Ye sabse bada security bug hai.
2. 401 ke baad return missing hai. Token na ho to response bhej diya, lekin code aage chalta rehta hai.
3. Bearer format nahi hai. Header sirf raw token bhejta hai, Bearer <token> nahi.
4. Token mein expiry nahi hai. jwt.sign mein expiresIn nahi diya, to token kabhi expire nahi hoga.
5. JWT_SECRET undefined ho sakta hai. Env set na ho to server silently galat chalega. Startup par check hona chahiye.
6. Password hardcoded aur plain text hai. Real app mein DB se user nikal ke bcrypt.compare karna chahiye.
7. Login mein response.ok check nahi hota. 401 par bhi data.success undefined hota hai, aur user ko koi error message nahi dikhta.
8. Dashboard mein token null ho sakta hai. "Authorization": null header mein "null" string ban jaata hai. Token na ho to login par redirect karna chahiye.
9. Dashboard 401 handle nahi karta. Expired ya invalid token par bhi data.message undefined, to "Loading dashboard..." hamesha dikhta rahega.
10. Token localStorage mein hai. XSS se chori ho sakta hai.
Extra points: login ke baad navigation nahi hai, TypeScript types nahi hain, aur Content-Type header GET request mein zaroori nahi hai.
Q1–Q8 ke jawab
Q1. CORS mein kya missing hai?
Honest baat ye hai ki default cors() preflight (OPTIONS) aur Authorization header ko reflect kar deta hai, isliye ye code kaam kar sakta hai. Lekin explicit config missing hai:
- methods aur allowedHeaders: ["Content-Type", "Authorization"]
- credentials: true (agar cookie use karo)
- origin ko env variable se lena (production URL alag hoga)
Preflight tab hota hai jab Content-Type: application/json ya Authorization jaisa custom header bhejo. Browser pehle OPTIONS request bhejta hai aur server se permission maangta hai.

Q2. Kya jwt.decode() correct hai?
Nahi. decode sirf payload padhta hai, signature aur expiry check nahi karta. Authentication ke liye hamesha jwt.verify() use karo. Ye galat signature ya expired token par error throw karta hai.

Q3. Authorization header ka format?
Authorization: Bearer <token>. Server mein split(" ") karke dono parts check karo.

Q4. 401 ke baad return kyun zaroori hai?
res.json() function ko rokta nahi hai. Bina return ke code try block mein jaata hai, jwt.decode(undefined) null deta hai, next() call ho jaata hai, aur route dobara response bhejta hai. Result: ERR_HTTP_HEADERS_SENT error. Aur worst case mein bina token ke protected route chal jaata hai.

Q5. Expiry aur signature verification?
Sign karte waqt { expiresIn: "15m" } do. Verify karte waqt jwt.verify(token, JWT_SECRET, { algorithms: ["HS256"] }) use karo. Expired token par TokenExpiredError aata hai, to 401 bhejo.

Q6. Login ka HTTP error handling correct hai?
Nahi. fetch sirf network failure par reject hota hai, 401/500 par nahi. response.ok check karo aur error state se user ko message dikhao.

Q7. Dashboard 401 handle karta hai?
Nahi. 401 aane par token hatao aur login page par bhejo.

Q8. localStorage ke risks?
- XSS attack hone par koi bhi script localStorage.getItem("token") padh sakti hai.
- Token browser mein tab tak rehta hai jab tak manually delete na ho.
- Safer option: httpOnly, secure, sameSite cookie. Tab CSRF ka dhyan rakhna padta hai (sameSite aur CSRF token).
- Short expiry wala access token aur refresh token ka pattern use karo.
Q9. Corrected code
server.js

js
const express = require("express");
const cors = require("cors");
const jwt = require("jsonwebtoken");

const JWT_SECRET = process.env.JWT_SECRET;
if (!JWT_SECRET) {
  throw new Error("JWT_SECRET env variable set karo");
}

const app = express();
app.use(express.json());

app.use(
  cors({
    origin: process.env.CLIENT_ORIGIN || "http://localhost:5173",
    methods: ["GET", "POST"],
    allowedHeaders: ["Content-Type", "Authorization"],
  })
);

// Login API
app.post("/api/login", async (req, res) => {
  const { email, password } = req.body || {};

  if (!email || !password) {
    return res.status(400).json({ message: "Email aur password required hai" });
  }

  // Demo only: real app mein DB + bcrypt.compare use karo
  const user = { id: "123", email: "test@gmail.com", role: "user" };

  if (email !== user.email || password !== "123456") {
    return res.status(401).json({ message: "Invalid credentials" });
  }

  const token = jwt.sign({ id: user.id, role: user.role }, JWT_SECRET, {
    expiresIn: "15m",
    algorithm: "HS256",
  });

  res.json({ success: true, token });
});

// Authentication middleware
function authenticate(req, res, next) {
  const authHeader = req.headers.authorization;

  if (!authHeader) {
    return res.status(401).json({ message: "Token missing" });
  }

  const [scheme, token] = authHeader.split(" ");
  if (scheme !== "Bearer" || !token) {
    return res.status(401).json({ message: "Invalid authorization format" });
  }

  try {
    const decoded = jwt.verify(token, JWT_SECRET, { algorithms: ["HS256"] });
    req.user = decoded;
    next();
  } catch (error) {
    const message =
      error.name === "TokenExpiredError" ? "Token expired" : "Invalid token";
    return res.status(401).json({ message });
  }
}

// Role check (403 example)
function authorize(...roles) {
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({ message: "Access denied" });
    }
    next();
  };
}

// Protected API
app.get("/api/dashboard", authenticate, authorize("user", "admin"), (req, res) => {
  res.json({ message: "Welcome to dashboard", user: req.user });
});

app.listen(5000, () => console.log("Server running on port 5000"));
Login.tsx

tsx
import { useState } from "react";

interface LoginResponse {
  success?: boolean;
  token?: string;
  message?: string;
}

function Login() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);

  const handleLogin = async () => {
    setError("");
    setLoading(true);

    try {
      const response = await fetch("http://localhost:5000/api/login", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ email, password }),
      });

      const data: LoginResponse = await response.json();

      if (!response.ok || !data.success || !data.token) {
        setError(data.message || "Login failed");
        return;
      }

      localStorage.setItem("token", data.token);
      window.location.href = "/dashboard"; // ya react-router ka navigate()
    } catch (err) {
      setError("Server se connect nahi ho paya");
    } finally {
      setLoading(false);
    }
  };

  return (
    <div>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="Email"
      />
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        placeholder="Password"
      />
      <button onClick={handleLogin} disabled={loading}>
        {loading ? "Logging in..." : "Login"}
      </button>
      {error && <p style={{ color: "red" }}>{error}</p>}
    </div>
  );
}

export default Login;
Dashboard.tsx

tsx
import { useEffect, useState } from "react";

function Dashboard() {
  const [message, setMessage] = useState("");
  const [error, setError] = useState("");

  useEffect(() => {
    const token = localStorage.getItem("token");

    if (!token) {
      window.location.href = "/login";
      return;
    }

    const controller = new AbortController();

    const loadDashboard = async () => {
      try {
        const res = await fetch("http://localhost:5000/api/dashboard", {
          headers: { Authorization: `Bearer ${token}` },
          signal: controller.signal,
        });

        if (res.status === 401) {
          localStorage.removeItem("token");
          window.location.href = "/login";
          return;
        }

        if (res.status === 403) {
          setError("Aapko access nahi hai");
          return;
        }

        if (!res.ok) {
          setError("Kuch galat ho gaya");
          return;
        }

        const data = await res.json();
        setMessage(data.message);
      } catch (err) {
        if ((err as Error).name !== "AbortError") {
          setError("Server se connect nahi ho paya");
        }
      }
    };

    loadDashboard();
    return () => controller.abort();
  }, []);

  if (error) return <h1>{error}</h1>;
  return <h1>{message || "Loading dashboard..."}</h1>;
}

export default Dashboard;
Raj! 🔥 This is a very good submission. Especially your CORS explanation — you didn't blindly assume that CORS configuration was completely broken. You checked what the default middleware actually does.

Let's review it like a senior developer.
1. Q1–Q8: Concept Review
Question	Result	Feedback
Q1. CORS	✅	Good understanding of default CORS behaviour.
Q2. JWT decode vs verify	✅	Correct security distinction.
Q3. Bearer token	✅	Correct format.
Q4. Missing return	✅	Correct root cause.
Q5. JWT expiry	✅	Correct implementation.
Q6. Login error handling	✅	Correct response.ok understanding.
Q7. Dashboard 401	✅	Correct token cleanup and redirect.
Q8. localStorage security	✅	Good XSS and HttpOnly cookie understanding.
8/8 concepts understood.
2. Backend Code Review
✅ JWT verification
Your implementation:
const decoded = jwt.verify(token, JWT_SECRET, {
  algorithms: ["HS256"]
});

req.user = decoded;
Correct.

You have handled:
- Invalid signatures.
- Expired tokens.
- Missing tokens.
- Incorrect Bearer format.
- Algorithm restriction.
⚠️ Improvement 1: Validate JWT payload
jwt.verify() validates the token signature and registered claims, but it doesn't guarantee that your application-specific payload is valid.

For example, validate that:
typeof decoded.id === "string"
typeof decoded.role === "string"
Otherwise, a correctly signed token with an unexpected payload could cause problems.
⚠️ Improvement 2: CORS and credentials
Your current CORS configuration is valid for Bearer-token authentication.

However, if you later switch to HttpOnly cookies, you'll need:
app.use(cors({
  origin: process.env.CLIENT_ORIGIN,
  credentials: true
}));
And frontend:
fetch(url, {
  credentials: "include"
});
Remember: cookie-based authentication also needs appropriate CSRF protection.
⚠️ Improvement 3: Login security
You correctly marked the hardcoded password as demo-only.

A production implementation should use:
const isValid = await bcrypt.compare(
  password,
  user.password
);
Also add rate limiting and generic invalid-credentials responses.
3. Frontend Code Review
✅ Login implementation
Good decisions:
- Loading state.
- Error state.
- HTTP status validation.
- Token validation.
- Navigation after login.
- finally for loading cleanup.
One small improvement:

Your response.json() can itself throw if the server returns invalid JSON or an HTML error page.

You can handle that separately if your API may return inconsistent responses.
⚠️ Dashboard loading state
Currently:
if (error) return <h1>{error}</h1>;

return <h1>{message || "Loading dashboard..."}</h1>;
This has a small UX issue.

If the API successfully returns an empty message, the page will keep displaying "Loading dashboard..." even though loading has finished.

Better:
const [loading, setLoading] = useState(true);
Then:
if (loading) return <h1>Loading...</h1>;
if (error) return <h1>{error}</h1>;

return <h1>{message}</h1>;
Set loading to false in finally, taking care not to update state after an aborted request.
4. One Important Security Concept
You mentioned:
HttpOnly cookies are safer than localStorage.

Correct, but understand this distinction:
Storage	JavaScript can read token?	Main concern
localStorage	Yes	XSS token theft
sessionStorage	Yes	XSS token theft
HttpOnly cookie	No	CSRF and cookie configuration
HttpOnly cookies reduce direct token theft through JavaScript, but they don't prevent XSS from performing actions through the user's browser.

No storage method makes an application automatically secure.
🏆 Day 14 Progress
Challenge	Topic	Status
1	API Integration	✅
2	CORS & Authentication	✅
3	API Response & TypeScript	⏳
4	Token Management	⏳
5	Full-Stack Error Handling	⏳
Next: Challenge 3 – API Response & TypeScript Mismatch
Is challenge mein hum ek interesting problem debug karenge:
- Backend response structure changes.
- TypeScript interface incorrect hai.
- API returns nullable fields.
- Frontend crashes while accessing nested objects.
- Runtime API data aur compile-time types mismatch karte hain.
- Type assertions hide actual bugs.
Raj, Challenge 2 completed! 🚀

Next challenge start karne ke liye bolo: code do.
code do
Chalo Raj! 🔥 Day 14 – Challenge 3: API Response & TypeScript Mismatch

Is baar hum TypeScript ke ek important real-world problem ko debug karenge: Backend ka actual response aur frontend ke expected types match nahi kar rahe.
🧪 Scenario
Tum ek User Profile Dashboard bana rahe ho.
- Frontend: React + TypeScript
- Backend: Node.js + Express
- Database: MongoDB
Problem:
- API response successfully aa raha hai.
- TypeScript mein koi compilation error nahi hai.
- Lekin browser mein application crash ho rahi hai.
- Kuch users ka data display hota hai, kuch ka nahi.
1. Backend Code – server.js
const express = require("express");
const app = express();

const users = [
    {
        _id: "101",
        name: "Raj",
        email: "raj@gmail.com",
        age: 20,
        address: {
            city: "Ahmedabad",
            country: "India"
        },
        skills: ["React", "Node.js"]
    },
    {
        _id: "102",
        name: "Aman",
        email: "aman@gmail.com",
        age: null,
        address: null,
        skills: null
    }
];

app.get("/api/users", (req, res) => {
    res.json({
        success: true,
        data: users,
        total: users.length
    });
});

app.get("/api/users/:id", (req, res) => {
    const user = users.find(u => u._id === req.params.id);

    if (!user) {
        return res.status(404).json({
            success: false,
            message: "User not found"
        });
    }

    res.json({
        success: true,
        data: user
    });
});

app.listen(5000);
2. Frontend Types – types.ts
export interface User {
    id: number;
    name: string;
    email: string;
    age: number;
    address: {
        city: string;
        country: string;
    };
    skills: string[];
}

export interface ApiResponse {
    success: boolean;
    users: User[];
}
3. Frontend Code – UserList.tsx
import { useEffect, useState } from "react";
import type { User, ApiResponse } from "./types";

function UserList() {
    const [users, setUsers] = useState<User[]>([]);

    useEffect(() => {
        fetch("http://localhost:5000/api/users")
            .then(res => res.json())
            .then((data: ApiResponse) => {
                setUsers(data.users);
            });
    }, []);

    return (
        <div>
            <h1>User List</h1>

            {users.map(user => (
                <div key={user.id}>
                    <h3>{user.name}</h3>
                    <p>{user.email}</p>
                    <p>{user.age.toFixed(0)}</p>
                    <p>{user.address.city}</p>

                    {user.skills.map(skill => (
                        <span key={skill}>{skill} </span>
                    ))}
                </div>
            ))}
        </div>
    );
}

export default UserList;
4. Frontend Code – UserProfile.tsx
import { useEffect, useState } from "react";
import type { User } from "./types";

function UserProfile({ userId }: { userId: string }) {
    const [user, setUser] = useState<User | null>(null);

    useEffect(() => {
        fetch(`http://localhost:5000/api/users/${userId}`)
            .then(res => res.json())
            .then(data => {
                setUser(data.data as User);
            });
    }, []);

    if (!user) {
        return <h2>Loading...</h2>;
    }

    return (
        <div>
            <h1>{user.name}</h1>
            <p>{user.address.city}</p>
            <p>{user.age.toFixed(0)}</p>
        </div>
    );
}

export default UserProfile;
🎯 Your Debugging Tasks
Find at least 10 bugs or potential problems.
Question	Task
Q1	Backend response structure aur ApiResponse interface mein kya mismatch hai?
Q2	MongoDB _id vs TypeScript id ka issue kya hai?
Q3	age, address aur skills nullable hain. Interface kaise correct karoge?
Q4	data.users undefined hone par kya hoga?
Q5	as User TypeScript assertion actual API data validate kyun nahi karta?
Q6	user.address.city kab crash karega? Isko safely kaise handle karoge?
Q7	user.age.toFixed(0) mein kya problem hai?
Q8	useEffect mein userId dependency missing hone se kya issue hoga?
Q9	404 response ko frontend properly handle kar raha hai?
Q10	Zod jaise runtime validation library ka kya benefit hai?
🏁 Final Task
Corrected implementation likho:
1. types.ts
2. UserList.tsx
3. UserProfile.tsx
Backend ko bhi modify kar sakte ho agar zaroorat ho.
Special focus
Aaj ek important difference samajhna hai:
- TypeScript: Compile time par types check karta hai.
- Runtime validation: Actual incoming data ko validate karta hai.
Example: TypeScript ko tum bata sakte ho ki age number hai, lekin API sach mein number bhej rahi hai ya null, ye runtime validation hi confirm karega.

Pehle khud debug karo, Raj. Solution abhi nahi dunga. 💻
Day 2 Answers (Hinglish mein)
Bugs ki list (12 mile)
1. CORS missing hai backend mein. Frontend localhost:5173 se localhost:5000 ko call karta hai. cors() ke bina browser request block kar dega. Ye pehla bug hai jo chalate hi dikhega.
2. Response shape mismatch. Backend data bhejta hai, lekin ApiResponse aur UserList users expect karte hain.
3. _id vs id. Backend _id: string deta hai, interface mein id: number hai.
4. Nullable fields ka type galat hai. age, address, skills null ho sakte hain, interface mein non-null hain.
5. data.users undefined hai, to setUsers(undefined) hota hai aur users.map crash karta hai.
6. key={user.id} undefined hai, to React key warning aur galat re-render hoga.
7. user.age.toFixed(0) Aman (age null) par crash karta hai. Age integer hai, to toFixed ki zaroorat hi nahi.
8. user.address.city Aman par crash karta hai, kyunki null.city TypeError deta hai.
9. user.skills.map bhi Aman par crash karta hai.
10. Error handling zero hai. res.ok check nahi, .catch nahi, error state nahi, aur loading state alag nahi hai.
11. useEffect mein userId dependency missing hai (UserProfile).
12. 404 par data.data undefined hota hai, to user undefined ban jaata hai aur UI hamesha "Loading..." dikhata rehta hai.
Extra: ApiResponse mein total missing hai, request cancel (AbortController) nahi hai, aur as User runtime par kuch check nahi karta.
Q1–Q10 ke jawab
Q1. Backend { success, data, total } bhejta hai. Interface { success, users } maanta hai. Fix: ya to interface badlo (data, total), ya backend badlo. Hum interface badal rahe hain.

Q2. MongoDB ka _id ObjectId hota hai, JSON mein string ban jaata hai. TypeScript mein id: number likha hai, to type aur real data alag hain. Fix: _id: string rakho, ya backend par id mein map karo. TypeScript runtime par kuch check nahi karta, isliye mismatch silently chalta hai aur baad mein bug banta hai.

Q3.

ts
age: number | null;
address: { city: string; country: string } | null;
skills: string[] | null;
Rule: backend null bheje to type mein | null zaroor likho.

Q4. setUsers(undefined) hone par agle render mein users.map par TypeError: Cannot read properties of undefined (reading 'map') aata hai aur poora component crash ho jaata hai. TypeScript ye isliye nahi pakadta kyunki data: ApiResponse annotation tum khud lagate ho, compiler ise sach maan leta hai.

Q5. as User sirf compiler ko bolta hai "mujh par bharosa karo". Runtime par koi check nahi hota. 404 ka { success: false, message } bhi User ban jaata hai (aur is case mein undefined), phir crash baad mein kahin aur hota hai.

Q6. address null ho (Aman) ya API us field ke bina bheje, tab user.address.city crash karega. Safe tareeka:

tsx
{user.address?.city ?? "City not available"}
Q7. Do problems hain: (1) age null hai to null.toFixed crash karta hai. (2) Age integer hoti hai, toFixed(0) ka koi use nahi. Fix: {user.age ?? "N/A"}.

Q8. Dependency array [] hai, to effect sirf first render par chalta hai. Agar userId 101 se 102 hoga to naya data fetch nahi hoga, purana user dikhta rahega. Fix: [userId] do, aur request cancel karo taaki purani request ka response naye ko overwrite na kare (race condition).

Q9. Nahi. fetch 404 par reject nahi karta. res.json() chal jaata hai, data.data undefined hota hai, user undefined rehta hai aur "Loading..." hamesha dikhta hai. Fix: res.status === 404 alag handle karo aur "User not found" dikhao.

Q10. Zod ke benefits:
- Runtime validation: API ka data actually schema se match karta hai ya nahi, ye check hota hai.
- Single source of truth: schema se z.infer type nikalta hai, to type aur validation alag likhne nahi padte.
- Mismatch jaldi pakda jaata hai, aur error wahin dikhta hai jahan data aaya, crash kahin aur nahi hota.
- Clear error messages: kaun sa field galat hai ye pata chalta hai.
Final Task: Corrected code
Pehle Zod install karo: npm install zod

server.js (sirf CORS aur ek chhota fix)

js
const express = require("express");
const cors = require("cors");

const app = express();
app.use(cors({ origin: process.env.CLIENT_ORIGIN || "http://localhost:5173" }));

const users = [
  {
    _id: "101",
    name: "Raj",
    email: "raj@gmail.com",
    age: 20,
    address: { city: "Ahmedabad", country: "India" },
    skills: ["React", "Node.js"],
  },
  {
    _id: "102",
    name: "Aman",
    email: "aman@gmail.com",
    age: null,
    address: null,
    skills: null,
  },
];

app.get("/api/users", (req, res) => {
  res.json({ success: true, data: users, total: users.length });
});

app.get("/api/users/:id", (req, res) => {
  const user = users.find((u) => u._id === req.params.id);

  if (!user) {
    return res.status(404).json({ success: false, message: "User not found" });
  }

  res.json({ success: true, data: user });
});

app.listen(5000, () => console.log("Server running on port 5000"));
types.ts

ts
import { z } from "zod";

export const UserSchema = z.object({
  _id: z.string(),
  name: z.string(),
  email: z.string(),
  age: z.number().nullable(),
  address: z
    .object({
      city: z.string(),
      country: z.string(),
    })
    .nullable(),
  skills: z.array(z.string()).nullable(),
});

export const UserListResponseSchema = z.object({
  success: z.boolean(),
  data: z.array(UserSchema),
  total: z.number(),
});

export const UserResponseSchema = z.object({
  success: z.boolean(),
  data: UserSchema,
});

export type User = z.infer<typeof UserSchema>;
export type UserListResponse = z.infer<typeof UserListResponseSchema>;
export type UserResponse = z.infer<typeof UserResponseSchema>;
UserList.tsx

tsx
import { useEffect, useState } from "react";
import { UserListResponseSchema } from "./types";
import type { User } from "./types";

function UserList() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    const controller = new AbortController();

    const loadUsers = async () => {
      try {
        const res = await fetch("http://localhost:5000/api/users", {
          signal: controller.signal,
        });

        if (!res.ok) {
          setError(`Request failed (${res.status})`);
          return;
        }

        const json = await res.json();
        const parsed = UserListResponseSchema.safeParse(json);

        if (!parsed.success) {
          console.error(parsed.error);
          setError("Server se galat format ka data aaya");
          return;
        }

        setUsers(parsed.data.data);
      } catch (err) {
        if ((err as Error).name !== "AbortError") {
          setError("Server se connect nahi ho paya");
        }
      } finally {
        if (!controller.signal.aborted) setLoading(false);
      }
    };

    loadUsers();
    return () => controller.abort();
  }, []);

  if (loading) return <h2>Loading...</h2>;
  if (error) return <h2>{error}</h2>;
  if (users.length === 0) return <h2>Koi user nahi mila</h2>;

  return (
    <div>
      <h1>User List</h1>

      {users.map((user) => (
        <div key={user._id}>
          <h3>{user.name}</h3>
          <p>{user.email}</p>
          <p>Age: {user.age ?? "N/A"}</p>
          <p>City: {user.address?.city ?? "N/A"}</p>

          <div>
            {user.skills && user.skills.length > 0
              ? user.skills.map((skill) => <span key={skill}>{skill} </span>)
              : "No skills added"}
          </div>
        </div>
      ))}
    </div>
  );
}

export default UserList;
UserProfile.tsx

tsx
import { useEffect, useState } from "react";
import { UserResponseSchema } from "./types";
import type { User } from "./types";

function UserProfile({ userId }: { userId: string }) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    const controller = new AbortController();

    const loadUser = async () => {
      setLoading(true);
      setError("");
      setUser(null);

      try {
        const res = await fetch(
          `http://localhost:5000/api/users/${encodeURIComponent(userId)}`,
          { signal: controller.signal }
        );

        if (res.status === 404) {
          setError("User not found");
          return;
        }

        if (!res.ok) {
          setError(`Request failed (${res.status})`);
          return;
        }

        const json = await res.json();
        const parsed = UserResponseSchema.safeParse(json);

        if (!parsed.success) {
          console.error(parsed.error);
          setError("Server se galat format ka data aaya");
          return;
        }

        setUser(parsed.data.data);
      } catch (err) {
        if ((err as Error).name !== "AbortError") {
          setError("Server se connect nahi ho paya");
        }
      } finally {
        if (!controller.signal.aborted) setLoading(false);
      }
    };

    loadUser();
    return () => controller.abort();
  }, [userId]);

  if (loading) return <h2>Loading...</h2>;
  if (error) return <h2>{error}</h2>;
  if (!user) return null;

  return (
    <div>
      <h1>{user.name}</h1>
      <p>City: {user.address?.city ?? "N/A"}</p>
      <p>Age: {user.age ?? "N/A"}</p>
    </div>
  );
}

export default UserProfile;
Raj, excellent work! 🔥 Tumne 12 bugs identify kiye, aur corrected implementation bhi kaafi strong hai. Especially Zod integration, nullable types aur AbortController ka use sahi direction mein hai.

Main tumhare answers ko senior developer code review ki tarah check karta hoon.
1. Bug identification review
#	Your finding	Review
1	CORS missing	✅ Correct
2	Response shape mismatch	✅ Correct
3	_id vs id	✅ Correct
4	Nullable fields	✅ Correct
5	data.users undefined	✅ Correct
6	React key mismatch	✅ Correct
7	age.toFixed() crash	✅ Correct
8	address.city crash	✅ Correct
9	skills.map() crash	✅ Correct
10	Error handling missing	✅ Correct
11	Missing userId dependency	✅ Correct
12	404 handling	✅ Correct
Extra findings bhi valid hain:
- total missing from interface.
- AbortController missing.
- Type assertion runtime validation nahi karti.
Ek important nuance: CORS missing hone par browser cross-origin response ko block karega. Lekin iska matlab ye nahi ki backend request receive hi nahi karega. Simple GET request server tak pahunch sakti hai.
2. Corrected code review
✅ server.js
Tumhara implementation correct hai.

CORS configuration:
app.use(cors({
  origin: process.env.CLIENT_ORIGIN || "http://localhost:5173"
}));
Good! Production mein allowed origin ko environment variable se configure karna better hai.
✅ types.ts
Zod schema properly defined hai.
export type User = z.infer<typeof UserSchema>;
Ye bahut useful concept hai.

Ab tumhe manually User interface maintain nahi karna padta. Schema se TypeScript type generate ho jaata hai.

Ek optional improvement:
email: z.string().email(),
Isse email format bhi validate hoga.
✅ UserList.tsx
Tumne:
- Loading state
- Error state
- HTTP status checking
- Runtime validation
- Request cancellation
- Nullable field handling
Sab implement kiya hai.

Ek chhota improvement:
if (!res.ok) {
  throw new Error(`Request failed (${res.status})`);
}
Tumhara existing implementation bhi valid hai, lekin centralized catch-based error handling chahiye toh throw useful hai.
⚠️ UserProfile.tsx – Ek important hidden bug
Tumne userId dependency correctly add ki hai.
useEffect(() => {
  // Fetch user
}, [userId]);
Lekin ek subtle problem hai.

Maan lo:
1. userId = 101, request A start hui.
2. userId = 102, request B start hui.
3. Request A abort ho gayi.
4. Request B start ho gayi.
Tumne AbortController lagaya hai, which is good.

Lekin ek aur situation consider karo:

Agar purani request ka response already resolve ho chuka ho aur uske baad state update scheduled ho, toh kya hoga?

Is type ke edge cases ke liye request cancellation ke saath stale-response protection bhi useful ho sakti hai.

Real-world applications mein rapid user switching ke waqt is problem ko dhyan mein rakhna chahiye.
3. Ek aur important improvement
Tumhare code mein:
const json = await res.json();
const parsed = UserResponseSchema.safeParse(json);
Good approach.

Lekin production mein API response ka structure aur strict kar sakte ho:
export const UserResponseSchema = z.object({
  success: z.literal(true),
  data: UserSchema
});
Ab success sirf boolean nahi, specifically true hona chahiye.
4. Day 14 Progress
Challenge	Topic	Status
1	API Integration	✅
2	CORS & Authentication	✅
3	API Response & TypeScript	✅
4	Token Management	⏳
5	Full-Stack Error Handling	⏳
💡 Aaj ke 3 important takeaways
1. TypeScript types actual API data validate nahi karte.
2. Zod runtime validation provide karta hai.
3. API data mein nullable fields ko properly handle karna zaroori hai.
Challenge 3 completed! 🚀

Next hum Challenge 4 – Token Management karenge, jisme JWT expiration, refresh token, logout aur expired access token ke real-world bugs debug karenge.
ha shuru karo
Chalo Raj! 🔥 Day 14 ka Challenge 4 – Token Management Debugging shuru karte hain.

Is challenge mein hum real-world authentication problems debug karenge.
🧪 Challenge 4: JWT Token Management
Scenario
Tum ek Full-Stack application bana rahe ho.
- Frontend: React + TypeScript
- Backend: Node.js + Express
- Authentication: JWT
- Access Token: 15 minutes
- Refresh Token: 7 days
Application mein ye problems aa rahi hain:
1. Login ke baad dashboard open hota hai.
2. 15 minutes baad API requests fail hone lagti hain.
3. Page refresh karne par user logout ho jaata hai.
4. Logout karne ke baad bhi purana token work karta hai.
5. Multiple API requests ek saath 401 return karti hain.
Tumhe bugs identify karne hain.
1. Backend – auth.js
const express = require("express");
const jwt = require("jsonwebtoken");

const router = express.Router();

const users = [
    {
        id: 1,
        email: "raj@gmail.com",
        password: "123456"
    }
];

const refreshTokens = [];

router.post("/login", (req, res) => {
    const { email, password } = req.body;

    const user = users.find(
        u => u.email === email && u.password === password
    );

    if (!user) {
        res.status(401).json({
            message: "Invalid credentials"
        });
    }

    const accessToken = jwt.sign(
        { id: user.id },
        process.env.JWT_SECRET,
        { expiresIn: "15m" }
    );

    const refreshToken = jwt.sign(
        { id: user.id },
        process.env.JWT_SECRET
    );

    refreshTokens.push(refreshToken);

    res.json({
        accessToken,
        refreshToken
    });
});

router.post("/refresh", (req, res) => {
    const { refreshToken } = req.body;

    if (!refreshToken) {
        return res.status(401).json({
            message: "Refresh token required"
        });
    }

    const decoded = jwt.decode(refreshToken);

    const newAccessToken = jwt.sign(
        { id: decoded.id },
        process.env.JWT_SECRET,
        { expiresIn: "15m" }
    );

    res.json({
        accessToken: newAccessToken
    });
});

router.post("/logout", (req, res) => {
    const { refreshToken } = req.body;

    refreshTokens.filter(token => token !== refreshToken);

    res.json({
        message: "Logged out successfully"
    });
});

module.exports = router;
2. Backend Middleware – authMiddleware.js
const jwt = require("jsonwebtoken");

function authMiddleware(req, res, next) {
    const token = req.headers.authorization;

    if (!token) {
        res.status(401).json({
            message: "Token missing"
        });
    }

    try {
        const decoded = jwt.decode(token);

        req.user = decoded;

        next();
    } catch (error) {
        res.status(401).json({
            message: "Invalid token"
        });
    }
}

module.exports = authMiddleware;
3. Frontend – auth.ts
export interface AuthTokens {
    accessToken: string;
    refreshToken: string;
}

export function saveTokens(tokens: AuthTokens) {
    localStorage.setItem("accessToken", tokens.accessToken);
    localStorage.setItem("refreshToken", tokens.refreshToken);
}

export function getAccessToken() {
    return localStorage.getItem("accessToken");
}

export function logout() {
    localStorage.removeItem("accessToken");
}
4. Frontend – api.ts
import { getAccessToken } from "./auth";

export async function apiRequest(url: string) {
    const token = getAccessToken();

    const response = await fetch(url, {
        headers: {
            Authorization: token || ""
        }
    });

    if (response.status === 401) {
        const refreshToken = localStorage.getItem("refreshToken");

        const refreshResponse = await fetch(
            "http://localhost:5000/auth/refresh",
            {
                method: "POST",
                headers: {
                    "Content-Type": "application/json"
                },
                body: JSON.stringify({ refreshToken })
            }
        );

        const data = await refreshResponse.json();

        localStorage.setItem("accessToken", data.accessToken);

        return fetch(url, {
            headers: {
                Authorization: data.accessToken
            }
        });
    }

    return response;
}
🎯 Your Debugging Tasks
Find at least 12 bugs or potential security problems.
Question	Debugging Task
Q1	Login mein invalid credentials ke baad bhi code execute kyun hota hai?
Q2	Refresh token mein expiry missing hone se kya problem hogi?
Q3	jwt.decode() ki jagah jwt.verify() kyun use karna chahiye?
Q4	Access token aur refresh token ke liye same secret use karna safe hai?
Q5	Logout mein filter() use karne ke baad bhi token revoke kyun nahi ho raha?
Q6	logout() function refresh token remove kyun nahi karta?
Q7	Middleware mein Authorization header ka format kaise handle karna chahiye?
Q8	Multiple API requests ek saath 401 return karein toh kya problem hogi?
Q9	Refresh API fail ho jaaye toh frontend ko kya karna chahiye?
Q10	Refresh token ko localStorage mein rakhne ke security risks kya hain?
Q11	Refresh token rotation kya hota hai aur iska benefit kya hai?
Q12	JWT_SECRET missing ho toh application kaise behave karni chahiye?
Final Task
Corrected implementation likhna:
1. auth.js
2. authMiddleware.js
3. auth.ts
4. api.ts
Important: Refresh token ko secure tarike se manage karna aur concurrent 401 requests ko handle karna is challenge ka main focus hai.

Raj, pehle bugs identify karo aur apni reasoning likho. Main tumhe abhi solution nahi dunga. 💻
Bugs ki list (17 mile)
Backend: auth routes
1. Login mein return missing hai. 401 bhejne ke baad bhi code chalta hai aur user.id par undefined.id crash aata hai.
2. Password plain text mein hai. bcrypt se hash karo aur bcrypt.compare use karo.
3. Refresh token mein expiresIn nahi hai, to wo kabhi expire nahi hoga.
4. Dono tokens ka same secret hai. Alag secrets use karo.
5. Refresh route mein jwt.decode() hai, verify nahi. Koi bhi fake refresh token bana ke naya access token le sakta hai.
6. decoded null ho sakta hai (galat token), to decoded.id crash karta hai.
7. Refresh token store mein check nahi hota. Logout ke baad bhi purana token chalta rahega.
8. Logout mein filter() ka result assign nahi hua. filter naya array deta hai, purana array badalta nahi.
9. Refresh token rotation nahi hai.
10. refreshTokens in-memory array hai. Server restart par sab ud jaata hai. Real app mein DB/Redis chahiye, aur token hash karke store karo.
11. JWT_SECRET ka startup check nahi hai.
Backend: middleware
12. return missing hai token missing wale 401 mein, to code aage chalta hai.
13. jwt.decode() use hua hai, verify nahi. Auth middleware mein ye sabse bada hole hai.
14. Bearer format handle nahi hota.

Frontend
15. logout() sirf access token hatata hai. Refresh token localStorage mein rehta hai aur backend ko bataya bhi nahi jaata.
16. api.ts mein Bearer prefix nahi hai, aur refresh response check nahi hota (!ok par "undefined" string save ho jaayegi). Refresh fail hone par login par redirect nahi hota. Retry ka response bhi check nahi hota.
17. Concurrent 401s par kai refresh calls ek saath chalti hain. Tokens localStorage mein hain (XSS risk).
Q1–Q12 ke jawab
Q1. res.status(401).json(...) sirf response bhejta hai, function ko rokta nahi. Bina return ke agli line user.id chalti hai, user undefined hai, to TypeError aata hai aur request crash ho jaati hai. Hamesha return res.status(...) likho.

Q2. Refresh token chori ho jaaye to attacker hamesha ke liye naye access token bana sakta hai. Isko expire hona chahiye (jaise 7 din) aur server side par revoke bhi ho sake.

Q3. decode sirf payload padhta hai, signature check nahi karta. verify signature aur expiry dono check karta hai aur galat token par error deta hai.

Q4. Safe nahi hai. Same secret ho to ek token type doosre ki jagah accept ho sakta hai (token confusion), aur ek secret leak hone par dono toot jaate hain. ACCESS_SECRET aur REFRESH_SECRET alag rakho. Payload mein type field bhi daal sakte ho.

Q5. filter() naya array return karta hai, original refreshTokens ko change nahi karta. Result assign karna padega (let use karo), ya Set ka .delete() use karo.

Q6. Frontend logout() sirf accessToken hatata hai. refreshToken browser mein rehta hai, aur backend /auth/logout bhi call nahi hota. Isse token server par bhi valid rehta hai aur phir se use ho sakta hai.

Q7. Format Authorization: Bearer <token> hona chahiye. Middleware mein:

js
const [scheme, token] = (req.headers.authorization || "").split(" ");
if (scheme !== "Bearer" || !token) return res.status(401).json(...)
Q8. Agar 5 requests ek saath 401 laayein to 5 refresh calls ho jaayengi. Rotation ke saath problem badi hai: pehli call purana refresh token invalid kar degi, baaki 4 fail hongi aur user logout ho jayega. Fix: ek hi refreshPromise banao jise saari requests share karein (single-flight pattern).

Q9. Refresh fail ho to:
- Saare tokens clear karo
- User ko login page par bhejo
- Dobara retry loop mein mat fasao (sirf ek baar refresh karo)
Q10. localStorage JavaScript se readable hai. Ek XSS ho gaya to attacker refresh token chura leta hai, jo access token se zyada lamba chalta hai. Safer option: refresh token httpOnly + secure + sameSite cookie mein rakho (JS isse padh nahi sakta), access token memory mein rakho. Cookie ke saath CSRF protection (sameSite, CSRF token) bhi dhyan rakhni padti hai.

Q11. Rotation matlab har refresh par naya refresh token milta hai aur purana turant invalid ho jaata hai. Benefits:
- Chori hua token sirf ek baar chal sakta hai.
- Reuse detection: agar purana (used) token dobara aaye, to matlab kisi ne chori kiya hai. Us user ke saare tokens revoke kar do.
Q12. App ko startup par hi crash ho jaana chahiye (fail fast). Warna jwt.sign(..., undefined) har request par error dega, ya galat tareeke se kaam karega. Server start karne se pehle check karo aur clear error throw karo.
Corrected code
config.js

js
const ACCESS_SECRET = process.env.JWT_ACCESS_SECRET;
const REFRESH_SECRET = process.env.JWT_REFRESH_SECRET;

if (!ACCESS_SECRET || !REFRESH_SECRET) {
  throw new Error("JWT_ACCESS_SECRET aur JWT_REFRESH_SECRET set karo");
}

module.exports = { ACCESS_SECRET, REFRESH_SECRET };
authRoutes.js

js
const express = require("express");
const jwt = require("jsonwebtoken");
const bcrypt = require("bcrypt");
const { ACCESS_SECRET, REFRESH_SECRET } = require("./config");

const router = express.Router();

// Demo only: real app mein DB use karo
const users = [
  { id: 1, email: "raj@gmail.com", passwordHash: bcrypt.hashSync("123456", 10) },
];

// token -> userId  (real app: DB/Redis, token hash karke)
const refreshTokens = new Map();

function createAccessToken(userId) {
  return jwt.sign({ id: userId }, ACCESS_SECRET, {
    expiresIn: "15m",
    algorithm: "HS256",
  });
}

function createRefreshToken(userId) {
  return jwt.sign({ id: userId }, REFRESH_SECRET, {
    expiresIn: "7d",
    algorithm: "HS256",
  });
}

function revokeAllForUser(userId) {
  for (const [token, id] of refreshTokens) {
    if (id === userId) refreshTokens.delete(token);
  }
}

router.post("/login", async (req, res) => {
  const { email, password } = req.body || {};

  if (!email || !password) {
    return res.status(400).json({ message: "Email aur password required hai" });
  }

  const user = users.find((u) => u.email === email);
  const valid = user && (await bcrypt.compare(password, user.passwordHash));

  if (!valid) {
    return res.status(401).json({ message: "Invalid credentials" });
  }

  const accessToken = createAccessToken(user.id);
  const refreshToken = createRefreshToken(user.id);
  refreshTokens.set(refreshToken, user.id);

  res.json({ accessToken, refreshToken });
});

router.post("/refresh", (req, res) => {
  const { refreshToken } = req.body || {};

  if (!refreshToken) {
    return res.status(401).json({ message: "Refresh token required" });
  }

  let decoded;
  try {
    decoded = jwt.verify(refreshToken, REFRESH_SECRET, { algorithms: ["HS256"] });
  } catch (err) {
    return res.status(401).json({ message: "Invalid or expired refresh token" });
  }

  // Valid signature lekin store mein nahi: reuse ya logout ke baad use
  if (!refreshTokens.has(refreshToken)) {
    revokeAllForUser(decoded.id); // reuse detection
    return res.status(401).json({ message: "Refresh token reuse detected" });
  }

  // Rotation: purana hatao, naya pair do
  refreshTokens.delete(refreshToken);
  const newRefreshToken = createRefreshToken(decoded.id);
  refreshTokens.set(newRefreshToken, decoded.id);

  res.json({
    accessToken: createAccessToken(decoded.id),
    refreshToken: newRefreshToken,
  });
});

router.post("/logout", (req, res) => {
  const { refreshToken } = req.body || {};

  if (refreshToken) {
    refreshTokens.delete(refreshToken);
  }

  res.json({ message: "Logged out successfully" });
});

module.exports = router;
authMiddleware.js

js
const jwt = require("jsonwebtoken");
const { ACCESS_SECRET } = require("./config");

function authMiddleware(req, res, next) {
  const authHeader = req.headers.authorization;

  if (!authHeader) {
    return res.status(401).json({ message: "Token missing" });
  }

  const [scheme, token] = authHeader.split(" ");
  if (scheme !== "Bearer" || !token) {
    return res.status(401).json({ message: "Invalid authorization format" });
  }

  try {
    req.user = jwt.verify(token, ACCESS_SECRET, { algorithms: ["HS256"] });
    next();
  } catch (error) {
    const message =
      error.name === "TokenExpiredError" ? "Token expired" : "Invalid token";
    return res.status(401).json({ message });
  }
}

module.exports = authMiddleware;
auth.ts

ts
const API_URL = "http://localhost:5000";

export interface AuthTokens {
  accessToken: string;
  refreshToken: string;
}

export function saveTokens(tokens: AuthTokens) {
  localStorage.setItem("accessToken", tokens.accessToken);
  localStorage.setItem("refreshToken", tokens.refreshToken);
}

export function getAccessToken() {
  return localStorage.getItem("accessToken");
}

export function getRefreshToken() {
  return localStorage.getItem("refreshToken");
}

export function clearTokens() {
  localStorage.removeItem("accessToken");
  localStorage.removeItem("refreshToken");
}

export async function logout() {
  const refreshToken = getRefreshToken();

  try {
    if (refreshToken) {
      await fetch(`${API_URL}/auth/logout`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ refreshToken }),
      });
    }
  } finally {
    clearTokens(); // server fail ho tab bhi local clear
  }
}
api.ts

ts
import {
  getAccessToken,
  getRefreshToken,
  saveTokens,
  clearTokens,
} from "./auth";
import type { AuthTokens } from "./auth";

const API_URL = "http://localhost:5000";

// Single-flight: ek time par sirf ek refresh call
let refreshPromise: Promise<string> | null = null;

async function refreshAccessToken(): Promise<string> {
  const refreshToken = getRefreshToken();

  if (!refreshToken) {
    throw new Error("No refresh token");
  }

  const res = await fetch(`${API_URL}/auth/refresh`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ refreshToken }),
  });

  if (!res.ok) {
    throw new Error("Refresh failed");
  }

  const data: AuthTokens = await res.json();

  if (!data.accessToken || !data.refreshToken) {
    throw new Error("Invalid refresh response");
  }

  saveTokens(data); // rotation: dono naye save karo
  return data.accessToken;
}

function getFreshToken(): Promise<string> {
  if (!refreshPromise) {
    refreshPromise = refreshAccessToken().finally(() => {
      refreshPromise = null;
    });
  }
  return refreshPromise;
}

function redirectToLogin() {
  clearTokens();
  window.location.href = "/login";
}

export async function apiRequest(
  url: string,
  options: RequestInit = {}
): Promise<Response> {
  const send = (token: string | null) =>
    fetch(url, {
      ...options,
      headers: {
        ...(options.headers || {}),
        ...(token ? { Authorization: `Bearer ${token}` } : {}),
      },
    });

  const response = await send(getAccessToken());

  if (response.status !== 401) {
    return response;
  }

  try {
    const newToken = await getFreshToken();
    const retry = await send(newToken);

    if (retry.status === 401) {
      redirectToLogin();
    }

    return retry;
  } catch {
    redirectToLogin();
    throw new Error("Session expired");
  }
}
Raj! 🔥 This is a strong submission. Tumne sirf obvious bugs nahi pakde, balki refresh token rotation, token reuse detection aur concurrent refresh requests jaise advanced authentication concepts bhi correctly implement kiye.

Main tumhara code production-level perspective se review karunga.
1. Bug identification review
#	Your finding	Result
1	Missing return after invalid login	✅
2	Plain-text password	✅
3	Refresh token expiry missing	✅
4	Same secret for both tokens	✅
5	jwt.decode() instead of verify()	✅
6	Decoded token can be null	✅
7	Refresh token not checked in store	✅
8	filter() result ignored	✅
9	Refresh token rotation missing	✅
10	In-memory refresh token storage	✅
11	JWT secret startup validation	✅
12	Missing return in middleware	✅
13	Middleware uses decode	✅
14	Bearer format missing	✅
15	Logout doesn't clear both tokens	✅
16	Frontend refresh error handling	✅
17	Concurrent refresh requests	✅
17/17 findings correct. 🎯
2. Corrected code review
Tumhara implementation kaafi achha hai. Lekin kuch important improvements hain.
⚠️ Issue 1: Refresh token reuse detection
Tumne ye likha:
if (!refreshTokens.has(refreshToken)) {
    revokeAllForUser(decoded.id);

    return res.status(401).json({
        message: "Refresh token reuse detected"
    });
}
Conceptually correct.

Lekin ek subtle issue hai.

Suppose:
1. User logout karta hai.
2. Refresh token revoke ho jaata hai.
3. Koi purana token dobara use karta hai.
4. Tum saare user sessions revoke kar dete ho.
Ye legitimate logout ke baad bhi unnecessary session revocation kar sakta hai.

Better approach: Refresh token families maintain karo. Reuse detection tab family ke remaining tokens revoke kare.
⚠️ Issue 2: bcrypt.hashSync()
passwordHash: bcrypt.hashSync("123456", 10)
Demo ke liye acceptable hai.

Production mein asynchronous hashing prefer karo:
const passwordHash = await bcrypt.hash(password, 12);
Reason: Sync operation Node.js event loop block karta hai.
⚠️ Issue 3: Frontend header handling
Tumne:
...(options.headers || {})
Ye plain object ke case mein work karega.

Lekin Headers instance ya tuple-array headers ke case mein spread expected result nahi dega.

Better:
const headers = new Headers(options.headers);

if (token) {
    headers.set("Authorization", `Bearer ${token}`);
}
Phir:
fetch(url, {
    ...options,
    headers
});
⚠️ Issue 4: Request retry
Tumhara retry logic sahi hai.

Lekin ek important real-world issue:

Agar original request POST thi aur backend ne operation perform kar diya, lekin response kisi reason se 401 aa gaya, toh retry duplicate operation create kar sakta hai.

Isliye payment/order jaise sensitive operations mein idempotency keys useful hoti hain.
⚠️ Issue 5: Token storage
Tumne localStorage ke XSS risk ko correctly identify kiya.

Production architecture mein commonly:
Token	Storage
Access token	Memory
Refresh token	HttpOnly + Secure cookie
Cookie-based refresh ke saath CSRF protection bhi implement karni hogi.
3. Ek important advanced concept: Single-flight pattern
Tumhara code:
let refreshPromise: Promise<string> | null = null;
Ye bahut important implementation hai.

Imagine 5 API requests ek saath 401 return karti hain.

Without single-flight:
Request 1 → Refresh API
Request 2 → Refresh API
Request 3 → Refresh API
Request 4 → Refresh API
Request 5 → Refresh API
With single-flight:
Request 1 ─┐
Request 2 ─┤
Request 3 ─┼──→ One Refresh API
Request 4 ─┤
Request 5 ─┘
Sab requests same Promise ka result wait karti hain.

Isse refresh token rotation ke saath hone wali race conditions avoid hoti hain.
4. Day 14 Progress
Challenge	Topic	Status
1	API Integration	✅
2	CORS & Authentication	✅
3	API Response & TypeScript	✅
4	Token Management	✅
5	Full-Stack Error Handling	⏳
Aaj tumne kya master kiya?
- JWT access and refresh tokens
- Token verification
- Token rotation
- Token revocation
- Reuse detection
- Single-flight refresh
- Secure token storage concepts
- Authentication middleware
My review: Tum ab authentication ko sirf login/signup functionality ki tarah nahi, balki complete security lifecycle ki tarah samajhne lage ho.

Next hai Challenge 5 – Full-Stack Error Handling. Isme frontend, backend, database aur network errors ko ek consistent architecture mein debug karenge. 🚀
do
Chalo Raj! 🔥 Day 14 ka final challenge shuru karte hain.
Day 14 – Challenge 5: Full-Stack Error Handling
Difficulty: Advanced
🧪 Scenario
Tum ek blogging application develop kar rahe ho.

Technology:
- Frontend: React + TypeScript
- Backend: Node.js + Express
- Database: MongoDB + Mongoose
Application mein multiple problems aa rahi hain:
- Database disconnect hone par server crash ho raha hai.
- Invalid input par frontend blank ho jaata hai.
- API errors inconsistent hain.
- Kuch errors frontend tak pahunch hi nahi rahe.
- Production mein sensitive error details expose ho rahi hain.
Tumhe poore error-handling flow ko debug karna hai.
1. Backend – server.js
const express = require("express");
const mongoose = require("mongoose");
const blogRoutes = require("./routes/blogRoutes");

const app = express();

app.use(express.json());

app.use("/api/blogs", blogRoutes);

mongoose.connect(process.env.MONGO_URI);

app.listen(5000, () => {
    console.log("Server running on port 5000");
});
2. Backend – Blog.js
const mongoose = require("mongoose");

const blogSchema = new mongoose.Schema({
    title: {
        type: String,
        required: true
    },
    content: {
        type: String,
        required: true
    },
    author: {
        type: mongoose.Schema.Types.ObjectId,
        ref: "User",
        required: true
    }
});

module.exports = mongoose.model("Blog", blogSchema);
3. Backend – blogRoutes.js
const express = require("express");
const Blog = require("../models/Blog");

const router = express.Router();

router.post("/", async (req, res) => {
    const { title, content, author } = req.body;

    const blog = await Blog.create({
        title,
        content,
        author
    });

    res.status(201).json({
        success: true,
        blog
    });
});

router.get("/", async (req, res) => {
    const blogs = await Blog.find();

    res.json({
        success: true,
        blogs
    });
});

router.get("/:id", async (req, res) => {
    const blog = await Blog.findById(req.params.id);

    if (!blog) {
        res.status(404).json({
            success: false,
            message: "Blog not found"
        });
    }

    res.json({
        success: true,
        blog
    });
});

router.delete("/:id", async (req, res) => {
    await Blog.findByIdAndDelete(req.params.id);

    res.json({
        success: true,
        message: "Blog deleted"
    });
});

module.exports = router;
4. Backend – errorMiddleware.js
function errorMiddleware(err, req, res, next) {
    res.status(500).json({
        success: false,
        message: err.message,
        stack: err.stack
    });
}

module.exports = errorMiddleware;
5. Frontend – api.ts
export async function getBlogs() {
    const response = await fetch("http://localhost:5000/api/blogs");

    const data = await response.json();

    return data.blogs;
}

export async function createBlog(blog: {
    title: string;
    content: string;
    author: string;
}) {
    const response = await fetch("http://localhost:5000/api/blogs", {
        method: "POST",
        headers: {
            "Content-Type": "application/json"
        },
        body: JSON.stringify(blog)
    });

    return response.json();
}
6. Frontend – BlogList.tsx
import { useEffect, useState } from "react";
import { getBlogs } from "./api";

interface Blog {
    _id: string;
    title: string;
    content: string;
}

function BlogList() {
    const [blogs, setBlogs] = useState<Blog[]>([]);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        getBlogs().then(data => {
            setBlogs(data);
            setLoading(false);
        });
    }, []);

    if (loading) {
        return <h2>Loading...</h2>;
    }

    return (
        <div>
            <h1>Blogs</h1>

            {blogs.map(blog => (
                <div key={blog._id}>
                    <h3>{blog.title}</h3>
                    <p>{blog.content}</p>
                </div>
            ))}
        </div>
    );
}

export default BlogList;
🎯 Your Debugging Tasks
Find at least 15 bugs or potential problems.
Question	Task
Q1	MongoDB connect hone se pehle server start ho raha hai. Isse kya problem hogi?
Q2	Express 4 mein async route rejection kaise handle karoge?
Q3	Blog creation mein validation error aane par kya hoga?
Q4	findById() mein invalid MongoDB ObjectId aane par kya hoga?
Q5	Blog not found hone par bhi success response kyun execute ho sakta hai?
Q6	Delete API mein blog exist karta hai ya nahi, ye check kyun zaroori hai?
Q7	Error middleware mein stack expose karna dangerous kyun hai?
Q8	Error middleware ko Express application mein kahan register karna chahiye?
Q9	Error middleware mein next() kab use karna chahiye?
Q10	Frontend mein response.ok check kyun zaroori hai?
Q11	getBlogs() mein network error aane par kya hoga?
Q12	React component mein rejected Promise handle nahi hui toh kya problem hogi?
Q13	Loading state error aane par stuck kyun ho sakti hai?
Q14	TypeScript interface actual API response validate kyun nahi karta?
Q15	Production-level centralized error handling architecture kaise banaoge?
🏁 Final Task: Corrected Implementation
Tumhe ye files correct karni hain:
1. server.js
2. errorMiddleware.js
3. blogRoutes.js
4. api.ts
5. BlogList.tsx
Bonus Challenge ⭐
Ek consistent API error response design karo:
{
    "success": false,
    "error": {
        "code": "BLOG_NOT_FOUND",
        "message": "Blog not found"
    }
}
Har API error ka structure consistent hona chahiye.

Important: Pehle khud bugs identify karo. Main tumhare attempt ke baad detailed code review karunga. Is challenge ke baad Day 14 complete ho jayega! 🚀
server.js
1. Mongo connect hone se pehle server start ho jaata hai. mongoose.connect ka await ya .catch nahi hai.
2. MONGO_URI ka check nahi hai.
3. errorMiddleware register hi nahi hua. File bani hai lekin app mein use nahi ho rahi.
4. 404 handler nahi hai unknown routes ke liye.
5. CORS missing hai, aur express.json() par size limit nahi hai.
6. Graceful shutdown aur unhandledRejection handler nahi hai.
blogRoutes.js
7. Koi bhi async route mein try/catch nahi hai. Express 4 mein rejection next(err) tak nahi jaati.
8. create mein validation error handle nahi hota. Isse 400 milna chahiye.
9. findById mein invalid ObjectId par CastError aata hai (400 hona chahiye, 500 nahi).
10. Get-by-id mein 404 ke baad return missing hai, to res.json dobara chalta hai (ERR_HTTP_HEADERS_SENT).
11. Delete mein exist check nahi hai, to galat id par bhi "Blog deleted" milta hai.
12. Auth nahi hai, aur author body se aata hai. Koi bhi kisi ke naam se blog bana sakta hai ya delete kar sakta hai. Author req.user se aana chahiye, delete mein ownership check hona chahiye.
13. List mein pagination aur sorting nahi hai.

errorMiddleware.js
14. stack aur raw err.message client ko bhejna security leak hai.
15. Hamesha 500 deta hai. 400/404 jaise known errors ka alag status nahi hai. Logging bhi nahi hai, aur res.headersSent check nahi hai.

Frontend
16. response.ok check nahi hota, to 4xx/5xx par data.blogs undefined hota hai.
17. .catch nahi hai, to network error par loading hamesha true rehta hai. createBlog mein bhi error handling nahi hai.
18. Runtime validation nahi hai (TypeScript interface sirf compile time par kaam karta hai). BlogList mein error state, abort aur empty state nahi hain.
Q1–Q15 ke jawab
Q1. Server pehle se requests le raha hota hai, lekin DB connected nahi hota. Mongoose commands ko ~10 second buffer karta hai aur phir buffering timed out error deta hai. Connect fail ho jaaye to bhi server chalta rehta hai aur har request fail hoti hai. Fix: pehle await mongoose.connect(), fir app.listen(), aur connect fail par process.exit(1).

Q2. Express 4 async function ke rejected promise ko next(err) tak nahi pahunchata. Teen tareeke hain:
- har route mein try/catch + next(err)
- asyncHandler wrapper (hum yahi use kar rahe hain)
- express-async-errors package
Express 5 mein ye automatically handle hota hai.

Q3. Blog.create ValidationError throw karta hai. Express 4 mein ye unhandled promise rejection ban jaata hai. Node 15+ mein ye process ko crash kar sakta hai, ya request hang ho jaati hai. Sahi behavior: 400 + field-wise error details.

Q4. findById("abc") CastError throw karta hai (500 ban jaata hai). Fix: mongoose.isValidObjectId(id) se pehle check karo aur 400 INVALID_ID do.

Q5. res.status(404).json(...) sirf response bhejta hai, function rokta nahi. Bina return ke niche wala res.json({success:true, blog: null}) bhi chalta hai aur Cannot set headers after they are sent error aata hai.

Q6. Agar check nahi karoge to galat id par bhi "deleted" milega, jo client ko galat signal deta hai. findByIdAndDelete null deta hai jab doc nahi milta, to 404 do. Ownership check bhi zaroori hai (sirf author ya admin delete kare).

Q7. Stack trace mein file paths, folder structure, library versions aur kabhi-kabhi DB details hote hain. Attacker ko target karne mein madad milti hai. Client ko generic message do, details sirf server log mein rakho. Stack sirf development mein dikhao.

Q8. Saare routes aur 404 handler ke baad, sabse last mein app.use(errorMiddleware). Aur function ke 4 parameters (err, req, res, next) hone chahiye, warna Express ise error handler nahi maanta.

Q9. Jab res.headersSent true ho (response pehle hi stream ho chuka), tab return next(err) karo taaki Express ka default handler connection band kare. Dusra case: agar tumhare paas multiple error handlers hain (jaise logging handler, phir response handler), to pehla next(err) karke agle ko de.

Q10. fetch sirf network failure par reject hota hai, 404/500 par nahi. response.ok check nahi karoge to error response ko success data samajh ke use karoge (jaise data.blogs undefined).

Q11. fetch TypeError: Failed to fetch ke saath reject hota hai. getBlogs() ka promise reject hota hai, aur component mein .catch na ho to wo unhandled rejection ban jaata hai.

Q12. Console mein Unhandled Promise Rejection aata hai, UI jaisa ka taisa (stuck) rehta hai, aur user ko kuch pata nahi chalta. React Error Boundary async errors (promise/event handlers) nahi pakadta, wo sirf render ke errors pakadta hai.

Q13. setLoading(false) sirf .then ke andar hai. Error par wo line chalti hi nahi. Fix: try/catch/finally mein finally use karo (aur abort ho gaya ho to state mat badlo).

Q14. TypeScript interface compile time par hi rehta hai, run time par erase ho jaata hai. API kuch aur bheje to TypeScript ko pata nahi chalta. Fix: Zod se safeParse.

Q15. Production architecture:
1. AppError class (status, code, message, details) known errors ke liye.
2. asyncHandler wrapper taaki har route ka error next(err) pe jaaye.
3. Ek central error middleware jo Mongoose, JSON parse, JWT, Zod jaise errors ko AppError mein map kare.
4. 404 handler + consistent error response format (code + message).
5. Logging (pino/winston) with request id; client ko internals mat dikhao.
6. Process-level safety: unhandledRejection, uncaughtException, graceful shutdown.
7. Frontend: ek ApiError class, ek central request() helper, Zod validation, aur error UI (retry button).
8. Monitoring: Sentry jaisa tool.
Final Task: Corrected code
Install: npm install cors (backend), npm install zod (frontend)

utils/AppError.js

js
class AppError extends Error {
  constructor(status, code, message, details) {
    super(message);
    this.name = "AppError";
    this.status = status;
    this.code = code;
    this.details = details;
  }
}

module.exports = AppError;
utils/asyncHandler.js

js
const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);

module.exports = asyncHandler;
server.js

js
const express = require("express");
const cors = require("cors");
const mongoose = require("mongoose");
const blogRoutes = require("./routes/blogRoutes");
const { notFound, errorMiddleware } = require("./middleware/errorMiddleware");

const { MONGO_URI, PORT = 5000, CLIENT_ORIGIN = "http://localhost:5173" } = process.env;

if (!MONGO_URI) {
  throw new Error("MONGO_URI env variable set karo");
}

const app = express();

app.use(cors({ origin: CLIENT_ORIGIN }));
app.use(express.json({ limit: "10kb" }));

app.use("/api/blogs", blogRoutes);

app.use(notFound);          // unknown routes
app.use(errorMiddleware);   // hamesha sabse last

async function start() {
  try {
    await mongoose.connect(MONGO_URI);
    console.log("MongoDB connected");

    const server = app.listen(PORT, () => {
      console.log(`Server running on port ${PORT}`);
    });

    const shutdown = (signal) => {
      console.log(`${signal} mila, shutting down...`);
      server.close(async () => {
        await mongoose.connection.close();
        process.exit(0);
      });
    };

    process.on("SIGTERM", () => shutdown("SIGTERM"));
    process.on("SIGINT", () => shutdown("SIGINT"));
  } catch (err) {
    console.error("Startup failed:", err);
    process.exit(1);
  }
}

process.on("unhandledRejection", (reason) => {
  console.error("Unhandled rejection:", reason);
});

start();
middleware/errorMiddleware.js

js
const AppError = require("../utils/AppError");

function notFound(req, res, next) {
  next(
    new AppError(404, "ROUTE_NOT_FOUND", `Route ${req.method} ${req.originalUrl} not found`)
  );
}

// Alag-alag library errors ko AppError mein convert karta hai
function normalizeError(err) {
  if (err instanceof AppError) return err;

  if (err.name === "ValidationError") {
    const details = Object.values(err.errors).map((e) => ({
      field: e.path,
      message: e.message,
    }));
    return new AppError(400, "VALIDATION_ERROR", "Invalid input data", details);
  }

  if (err.name === "CastError") {
    return new AppError(400, "INVALID_ID", `Invalid value for ${err.path}`);
  }

  if (err.type === "entity.parse.failed") {
    return new AppError(400, "INVALID_JSON", "Malformed JSON body");
  }

  if (err.type === "entity.too.large") {
    return new AppError(413, "PAYLOAD_TOO_LARGE", "Request body too large");
  }

  return null; // unknown error
}

function errorMiddleware(err, req, res, next) {
  // Response pehle hi chala gaya ho to Express ko handle karne do
  if (res.headersSent) {
    return next(err);
  }

  const known = normalizeError(err);

  if (!known) {
    console.error(`[${req.method} ${req.originalUrl}]`, err); // server log mein poora error
  }

  const appError =
    known || new AppError(500, "INTERNAL_ERROR", "Something went wrong");

  const body = {
    success: false,
    error: {
      code: appError.code,
      message: appError.message,
    },
  };

  if (appError.details) {
    body.error.details = appError.details;
  }

  // Stack sirf development mein
  if (process.env.NODE_ENV !== "production" && !known) {
    body.error.stack = err.stack;
  }

  res.status(appError.status).json(body);
}

module.exports = { notFound, errorMiddleware };
routes/blogRoutes.js

js
const express = require("express");
const mongoose = require("mongoose");
const Blog = require("../models/Blog");
const AppError = require("../utils/AppError");
const asyncHandler = require("../utils/asyncHandler");

const router = express.Router();

// :id wale har route se pehle ObjectId validate hoga
router.param("id", (req, res, next, id) => {
  if (!mongoose.isValidObjectId(id)) {
    return next(new AppError(400, "INVALID_ID", "Invalid blog id"));
  }
  next();
});

router.post(
  "/",
  asyncHandler(async (req, res) => {
    const { title, content, author } = req.body || {};

    // Real app: author = req.user.id (auth middleware se), body se nahi
    const blog = await Blog.create({ title, content, author });

    res.status(201).json({ success: true, blog });
  })
);

router.get(
  "/",
  asyncHandler(async (req, res) => {
    const blogs = await Blog.find().sort({ _id: -1 }).lean();
    res.json({ success: true, blogs });
  })
);

router.get(
  "/:id",
  asyncHandler(async (req, res) => {
    const blog = await Blog.findById(req.params.id).lean();

    if (!blog) {
      throw new AppError(404, "BLOG_NOT_FOUND", "Blog not found");
    }

    res.json({ success: true, blog });
  })
);

router.delete(
  "/:id",
  asyncHandler(async (req, res) => {
    // Real app: auth + ownership check (blog.author === req.user.id)
    const blog = await Blog.findByIdAndDelete(req.params.id);

    if (!blog) {
      throw new AppError(404, "BLOG_NOT_FOUND", "Blog not found");
    }

    res.json({ success: true, message: "Blog deleted" });
  })
);

module.exports = router;
api.ts

ts
import { z } from "zod";

const API_URL = import.meta.env.VITE_API_URL ?? "http://localhost:5000";

// ---------- Schemas ----------
export const BlogSchema = z.object({
  _id: z.string(),
  title: z.string(),
  content: z.string(),
  author: z.string(),
});

const BlogListResponseSchema = z.object({
  success: z.boolean(),
  blogs: z.array(BlogSchema),
});

const BlogResponseSchema = z.object({
  success: z.boolean(),
  blog: BlogSchema,
});

const ErrorResponseSchema = z.object({
  success: z.literal(false),
  error: z.object({
    code: z.string(),
    message: z.string(),
  }),
});

export type Blog = z.infer<typeof BlogSchema>;

// ---------- Error class ----------
export class ApiError extends Error {
  status: number;
  code: string;

  constructor(status: number, code: string, message: string) {
    super(message);
    this.name = "ApiError";
    this.status = status;
    this.code = code;
  }
}

// ---------- Central request helper ----------
async function request<T>(
  path: string,
  schema: z.ZodType<T>,
  options: RequestInit = {}
): Promise<T> {
  let response: Response;

  try {
    response = await fetch(`${API_URL}${path}`, {
      ...options,
      headers: {
        "Content-Type": "application/json",
        ...(options.headers || {}),
      },
    });
  } catch (err) {
    if ((err as Error).name === "AbortError") throw err;
    throw new ApiError(0, "NETWORK_ERROR", "Server se connect nahi ho paya");
  }

  let json: unknown = null;
  try {
    json = await response.json();
  } catch {
    // body JSON nahi tha
  }

  if (!response.ok) {
    const parsedError = ErrorResponseSchema.safeParse(json);
    if (parsedError.success) {
      throw new ApiError(
        response.status,
        parsedError.data.error.code,
        parsedError.data.error.message
      );
    }
    throw new ApiError(
      response.status,
      "UNKNOWN_ERROR",
      `Request failed (${response.status})`
    );
  }

  const parsed = schema.safeParse(json);
  if (!parsed.success) {
    console.error(parsed.error);
    throw new ApiError(
      response.status,
      "INVALID_RESPONSE",
      "Server se galat format ka data aaya"
    );
  }

  return parsed.data;
}

// ---------- API functions ----------
export async function getBlogs(signal?: AbortSignal): Promise<Blog[]> {
  const data = await request("/api/blogs", BlogListResponseSchema, { signal });
  return data.blogs;
}

export async function createBlog(
  blog: { title: string; content: string; author: string },
  signal?: AbortSignal
): Promise<Blog> {
  const data = await request("/api/blogs", BlogResponseSchema, {
    method: "POST",
    body: JSON.stringify(blog),
    signal,
  });
  return data.blog;
}
BlogList.tsx

tsx
import { useEffect, useState } from "react";
import { getBlogs, ApiError } from "./api";
import type { Blog } from "./api";

function BlogList() {
  const [blogs, setBlogs] = useState<Blog[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");
  const [reloadKey, setReloadKey] = useState(0);

  useEffect(() => {
    const controller = new AbortController();

    const loadBlogs = async () => {
      setLoading(true);
      setError("");

      try {
        const data = await getBlogs(controller.signal);
        setBlogs(data);
      } catch (err) {
        if ((err as Error).name === "AbortError") return;
        setError(err instanceof ApiError ? err.message : "Kuch galat ho gaya");
      } finally {
        if (!controller.signal.aborted) setLoading(false);
      }
    };

    loadBlogs();
    return () => controller.abort();
  }, [reloadKey]);

  if (loading) return <h2>Loading...</h2>;

  if (error) {
    return (
      <div>
        <h2>{error}</h2>
        <button onClick={() => setReloadKey((k) => k + 1)}>Retry</button>
      </div>
    );
  }

  if (blogs.length === 0) return <h2>Abhi koi blog nahi hai</h2>;

  return (
    <div>
      <h1>Blogs</h1>

      {blogs.map((blog) => (
        <div key={blog._id}>
          <h3>{blog.title}</h3>
          <p>{blog.content}</p>
        </div>
      ))}
    </div>
  );
}

export default BlogList;
⭐ Bonus: Consistent error format
Har error ab isi shape mein aata hai:

json
{
  "success": false,
  "error": {
    "code": "BLOG_NOT_FOUND",
    "message": "Blog not found"
  }
}
Raj, Day 14 – Challenge 5 complete! 🔥

Tumhara debugging analysis kaafi strong tha. Sirf bugs identify nahi kiye, balki production-level error-handling architecture bhi design kiya.

Main tumhare answers aur code ko review karta hoon.
1. Bug identification review
Area	Review
Server startup & MongoDB	✅ Correct
Express 4 async errors	✅ Correct
Mongoose validation	✅ Correct
Invalid ObjectId	✅ Correct
Missing return after 404	✅ Correct
Delete existence check	✅ Correct
Authentication & ownership	✅ Correct
Pagination & sorting	✅ Correct
Stack trace security	✅ Correct
Error middleware order	✅ Correct
next(err) vs next()	✅ Correct
Fetch response.ok	✅ Correct
Network errors	✅ Correct
React Error Boundary	✅ Correct
Loading state	✅ Correct
TypeScript vs runtime validation	✅ Correct
Production error architecture	✅ Correct
Q1–Q15: All 15 answers are conceptually correct. 

Ek important nuance:

Express 4 mein unhandled async route rejection ka exact behavior Node version aur process configuration par depend karta hai. Request hang ho sakti hai, aur process-level unhandled rejection handling ke according process terminate bhi ho sakta hai.
2. Backend code review
✅ AppError.js
Good implementation.

Tumne custom error class banayi hai jisme:
- HTTP status
- Error code
- Message
- Additional details
Ye production applications mein useful pattern hai.

Small improvement: Error.captureStackTrace() add kar sakte ho, although modern JavaScript mein ye optional hai.
✅ asyncHandler.js
const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);
Perfect for Express 4.

Example:
router.get("/", asyncHandler(async (req, res) => {
  const blogs = await Blog.find();
  res.json(blogs);
}));
Agar promise reject hota hai, catch(next) automatically error middleware tak bhej deta hai.
⚠️ server.js – Important improvements
Tumhara startup sequence correct hai:
await mongoose.connect(MONGO_URI);
app.listen(PORT);
Lekin teen improvements zaroori hain:

1. unhandledRejection handling

Abhi tum sirf log kar rahe ho:
process.on("unhandledRejection", (reason) => {
  console.error("Unhandled rejection:", reason);
});
Production mein unexpected unhandled rejection ke baad application ko running rakhna safe nahi hota.

Better approach:
- Error log karo.
- Graceful shutdown initiate karo.
- Process exit karo.
- Process manager se restart karwao.
2. Graceful shutdown timeout

Agar server.close() callback kabhi complete nahi hota, shutdown indefinitely wait kar sakta hai.

Production mein shutdown timeout rakho.

3. Database connection errors

Initial connection ke baad bhi MongoDB disconnect ho sakta hai. Mongoose connection events monitor karo aur recovery strategy rakho.
3. Error middleware review
Tumhara normalizeError() approach achha hai.

Lekin kuch missing cases hain:
Error	Expected status
Mongoose ValidationError	400
Mongoose CastError	400
Duplicate key E11000	409
Invalid JSON	400
Payload too large	413
JWT invalid/expired	401
Unknown server error	500
Important: Duplicate email ya unique field violation ke liye MongoDB ka E11000 error bhi handle karna chahiye.

Ek aur security improvement:
if (process.env.NODE_ENV !== "production" && !known) {
  body.error.stack = err.stack;
}
Development mein stack expose karna debugging ke liye useful hai. Production mein bilkul nahi.

Tumhara res.headersSent handling correct hai.
4. blogRoutes.js review
Tumne router.param() ka use achhe se kiya hai.
router.param("id", (req, res, next, id) => {
  if (!mongoose.isValidObjectId(id)) {
    return next(new AppError(400, "INVALID_ID", "Invalid blog id"));
  }
  next();
});
Iska benefit:

Har :id route mein separately validation likhne ki zaroorat nahi.
⚠️ Three important improvements
1. Author authentication

Tumne comment mein likha hai:
// Real app: author = req.user.id
Correct, lekin actual implementation mein authentication middleware bhi lagana hoga:
router.post("/", authenticate, asyncHandler(...));
Aur author body se nahi, authenticated user se aana chahiye.

2. Ownership check

Abhi delete route kisi bhi authenticated user ko blog delete karne de sakta hai, agar ownership check implement nahi kiya.

3. Pagination

Tumne sorting add ki:
Blog.find().sort({ _id: -1 }).lean();
Good.

Lekin pagination abhi implement nahi hui.

Example:
const page = 1;
const limit = 10;

const blogs = await Blog.find()
  .sort({ createdAt: -1 })
  .skip((page - 1) * limit)
  .limit(limit)
  .lean();
Production mein query parameters validate karna bhi zaroori hai.
5. Frontend API review
Tumhara central request() helper ek strong implementation hai.

Particularly:
- Network error handling
- HTTP error handling
- Zod validation
- Custom ApiError
- AbortSignal support
- Consistent error response
⚠️ Important TypeScript issue
Tumne headers merge karne ke liye:
headers: {
  "Content-Type": "application/json",
  ...(options.headers || {}),
}
Likha hai.

Ye har valid HeadersInit format ke saath reliable nahi hai. options.headers Headers instance ya tuple array bhi ho sakta hai.

Better:
const headers = new Headers(options.headers);

if (!headers.has("Content-Type")) {
  headers.set("Content-Type", "application/json");
}
Phir fetch mein:
headers,
Isse different header formats correctly handle honge.

Ek aur improvement: Zod response schema mein author ko string assume kiya hai. Agar backend populated author object bhejta hai, schema fail karega. Schema API ke actual response contract ke according hona chahiye.
6. BlogList.tsx review
Tumne important React concepts correctly implement kiye:
- Loading state
- Error state
- Retry
- AbortController
- Empty state
- finally
- Functional state update
Particularly:
finally {
  if (!controller.signal.aborted) setLoading(false);
}
Good. Isse aborted request ke baad unnecessary state update nahi hota.

Ek small UX improvement: Retry ke waqt purane blogs ko temporarily hide karne ke bajaye loading indicator ke saath existing blogs bhi dikha sakte ho.
7. Final assessment
Skill	Assessment
JavaScript debugging	Strong
React debugging	Strong
TypeScript	Strong
Node.js backend	Strong
Express error handling	Strong
MongoDB debugging	Good
API integration	Strong
Production architecture	Good
Tum ab sirf syntax errors identify nahi kar rahe. Tum root cause, security, reliability aur production behavior ke perspective se code analyze kar rahe ho.
🎉 Day 14 Completed!
Aaj tumne ek complete error-handling architecture design kiya:

React → API Helper → Express Routes → Async Handler → Error Middleware → Client

Ye real-world full-stack applications mein bahut important hai.

Next: Day 15 – Authentication & Authorization Debugging

Ismein hum realistic bugs debug karenge:
- JWT token vulnerabilities
- Refresh token rotation
- Role-based access control
- Password reset vulnerabilities
- Protected React routes
Abhi Day 15 start nahi kar raha. Tumhare next message par shuru karenge.