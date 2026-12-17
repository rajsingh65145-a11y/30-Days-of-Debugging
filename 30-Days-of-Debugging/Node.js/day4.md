Let's go, Raj! 🔥 Welcome to Day 15 – Authentication & Authorization Debugging.

Aaj hum real-world authentication bugs debug karenge. Focus React + TypeScript frontend aur Node.js + Express backend par rahega.
🎯 Today's roadmap
Challenge	Topic
1	JWT Authentication Bugs
2	Refresh Token Rotation
3	Role-Based Access Control (RBAC)
4	Password Reset Vulnerabilities
5	Protected React Routes
Rules:
- Main buggy code dunga.
- Tum bugs identify karoge.
- Pehle tum khud debug karoge.
- Main tumhare answers aur corrected code review karunga.
- Zaroorat padne par hints milenge.
Challenge 1 – JWT Authentication Bugs 🔐
Scenario
Tum ek blogging application develop kar rahe ho.

User login karta hai, backend JWT generate karta hai aur frontend token ko store karta hai.

Lekin kuch users report kar rahe hain:
1. Invalid token ke bawajood API access mil raha hai.
2. Expired token par bhi user authenticated dikh raha hai.
3. Kabhi-kabhi unauthorized requests bhi protected route access kar leti hain.
Backend – authMiddleware.js
const jwt = require("jsonwebtoken");

function authenticate(req, res, next) {
  const token = req.headers.authorization?.split(" ")[1];

  if (!token) {
    res.status(401).json({
      success: false,
      message: "Token missing"
    });
  }

  try {
    const decoded = jwt.decode(token);

    req.user = decoded;

    next();

  } catch (error) {
    res.status(401).json({
      success: false,
      message: "Invalid token"
    });
  }
}

module.exports = authenticate;
Backend – authController.js
const jwt = require("jsonwebtoken");

function login(req, res) {
  const { email, password } = req.body;

  const user = users.find(u => u.email === email);

  if (!user || user.password !== password) {
    res.status(401).json({
      success: false,
      message: "Invalid credentials"
    });
  }

  const token = jwt.sign(
    {
      id: user.id,
      role: user.role
    },
    process.env.JWT_SECRET
  );

  res.json({
    success: true,
    token
  });
}

module.exports = { login };
Your Tasks 🧠
Identify the bugs:
1. jwt.decode() use karne mein kya security problem hai?
2. Invalid token verify karne ke liye kya use karna chahiye?
3. Token missing hone par return kyun zaroori hai?
4. Expired JWT ko kaise handle karoge?
5. Authorization header ka format validate karna kyun important hai?
6. Login mein invalid credentials ke baad kya problem hai?
7. Password comparison mein kya security issue hai?
8. JWT secret missing ho to kya hona chahiye?
9. JWT mein expiresIn kyun important hai?
10. Kya JWT payload mein password ya sensitive information rakhni chahiye?
Bonus: Dono files ka corrected code likho.

Abhi solutions nahi dunga. Pehle tum apna debugging analysis karo. 💪
1. jwt.decode() ki security problem
jwt.decode() sirf token ka payload base64 se decode karta hai, signature verify nahi karta. Koi bhi attacker apna fake token bana ke { "id": 1, "role": "admin" } bhej sakta hai aur tumhara middleware use accept kar lega. Matlab poori authentication bypass ho jaati hai.
2. Verify karne ke liye kya use karein
jwt.verify(token, process.env.JWT_SECRET) use karo. Ye signature check karta hai aur invalid ya tampered token par error throw karta hai (jo tumhara catch handle karega).
3. Token missing par return kyun zaroori
Bina return ke res.status(401).json(...) ke baad bhi code aage chalta rehta hai: jwt.decode(undefined) chalega, phir next() call hoga. Result: response bhej diya, phir bhi request protected route tak pahunch gayi, aur "Cannot set headers after they are sent" jaisa error bhi aa sakta hai. Fix: return res.status(401).json(...).
4. Expired JWT handle karna
jwt.verify expired token par TokenExpiredError throw karta hai. Catch mein alag se handle karo:

js
catch (error) {
  if (error.name === "TokenExpiredError") {
    return res.status(401).json({ success: false, message: "Token expired" });
  }
  return res.status(401).json({ success: false, message: "Invalid token" });
}
Frontend par 401 "Token expired" milne par refresh token flow ya re-login karwao.
5. Authorization header format validate karna
Abhi split(" ")[1] blindly chal raha hai. Header "Token abc", "Bearer" (bina token ke) ya kuch aur ho sakta hai, aur galat format se crash ya unexpected behaviour ho sakta hai. Sahi tareeka:

js
const authHeader = req.headers.authorization;
if (!authHeader || !authHeader.startsWith("Bearer ")) {
  return res.status(401).json({ success: false, message: "Invalid authorization format" });
}
const token = authHeader.split(" ")[1];
6. Login mein invalid credentials ke baad problem
Yahan bhi return missing hai. Response 401 bhej diya, lekin code aage chalta hai. Agar user undefined hai to user.id par TypeError crash hoga, aur agar password galat tha to bhi token ban jayega (response dobara bhejne ki koshish). Fix: return res.status(401).json(...).
7. Password comparison ka security issue
- user.password !== password ka matlab passwords plain text mein store hain. Database leak hua to sab passwords expose.
- Plain comparison timing attacks ke liye bhi weak hai.
Fix: passwords ko bcrypt (ya argon2) se hash karke store karo, aur login par await bcrypt.compare(password, user.passwordHash) use karo.

Ek aur tip: email aur password dono galat hone par same generic message do (jaisa tum already kar rahe ho), taaki attacker ko pata na chale ki email exist karta hai ya nahi.
8. JWT secret missing ho to
Agar process.env.JWT_SECRET undefined hai to jwt.sign error throw karega (ya galat setup mein weak signing ho sakti hai). App ko startup par hi fail hona chahiye:

js
if (!process.env.JWT_SECRET) {
  throw new Error("JWT_SECRET is not defined");
}
Isse misconfigured server production mein chalu hi nahi hoga. Secret lamba aur random bhi hona chahiye.
9. expiresIn kyun important hai
Bina expiry ke token hamesha ke liye valid rehta hai. Chori hua token kabhi expire nahi hoga. Isliye:

js
jwt.sign({ id: user.id, role: user.role }, process.env.JWT_SECRET, { expiresIn: "15m" });
Short-lived access token (15 min se 1 hour) rakho, aur lamba session chahiye to refresh token use karo.
10. Payload mein password ya sensitive info?
Bilkul nahi. JWT payload encrypted nahi hota, sirf base64 encoded hota hai, yaani koi bhi use padh sakta hai (jwt.io par paste karke). Payload mein sirf zaroori, non-sensitive cheezein rakho jaise id, role. Password, phone, card details, ya koi secret kabhi nahi.
Fixed version
authenticate.js

js
const jwt = require("jsonwebtoken");

function authenticate(req, res, next) {
  const authHeader = req.headers.authorization;

  if (!authHeader || !authHeader.startsWith("Bearer ")) {
    return res.status(401).json({ success: false, message: "Token missing or malformed" });
  }

  const token = authHeader.split(" ")[1];

  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch (error) {
    const message = error.name === "TokenExpiredError" ? "Token expired" : "Invalid token";
    return res.status(401).json({ success: false, message });
  }
}

module.exports = authenticate;
authController.js

js
const jwt = require("jsonwebtoken");
const bcrypt = require("bcrypt");

async function login(req, res) {
  const { email, password } = req.body;

  const user = users.find(u => u.email === email);

  if (!user || !(await bcrypt.compare(password, user.passwordHash))) {
    return res.status(401).json({ success: false, message: "Invalid credentials" });
  }

  const token = jwt.sign(
    { id: user.id, role: user.role },
    process.env.JWT_SECRET,
    { expiresIn: "15m" }
  );

  return res.json({ success: true, token });
}

module.exports = { login };
Raj! 🔥 Challenge 1 ka analysis strong hai. Tumne authentication ke core security concepts correctly understand kiye hain.

Chalo code review karte hain.
1. Your answers review
Question	Result
Q1 – jwt.decode() security	✅ Correct
Q2 – jwt.verify()	✅ Correct
Q3 – Missing return	✅ Correct
Q4 – Expired token	✅ Correct
Q5 – Bearer validation	✅ Correct
Q6 – Login missing return	✅ Correct
Q7 – Password hashing	✅ Correct
Q8 – JWT secret	✅ Correct
Q9 – Token expiry	✅ Correct
Q10 – Sensitive payload	✅ Correct
10/10 concepts correctly identified. 🎯
2. Corrected code review
✅ authenticate.js
Tumhara implementation correct hai.

Particularly:
req.user = jwt.verify(token, process.env.JWT_SECRET);
Ab server token ki signature aur expiry verify karta hai.

Ek small improvement:
const parts = authHeader.split(" ");

if (parts.length !== 2 || !parts[1]) {
  return res.status(401).json({
    success: false,
    message: "Invalid authorization format"
  });
}
Isse malformed headers bhi reject honge.

Important security improvement: JWT verification mein allowed algorithms explicitly restrict kar sakte ho:
jwt.verify(token, process.env.JWT_SECRET, {
  algorithms: ["HS256"]
});
Token generation mein bhi same algorithm specify karna chahiye.
⚠️ authController.js
Tumhara bcrypt implementation correct hai:
await bcrypt.compare(password, user.passwordHash)
Lekin production mein kuch additional checks chahiye:

1. Secret startup validation

Sirf login function ke andar secret check mat karo. Application startup par validate karo.

2. Input validation
if (
  typeof email !== "string" ||
  typeof password !== "string" ||
  !email.trim() ||
  !password
) {
  return res.status(400).json({
    success: false,
    message: "Invalid input"
  });
}
3. User ID

JWT payload mein id ke saath standard sub claim use karna bhi achha practice hai.

Example:
{
  sub: user.id,
  role: user.role
}
4. Async error handling

Tumhara login async function hai. Express 4 mein ise asyncHandler ke andar wrap karna chahiye, taaki unexpected errors central error middleware tak pahunch sakein.
3. Important concepts to remember
Function	Purpose
jwt.decode()	Payload read karta hai
jwt.verify()	Signature + expiry verify karta hai
jwt.sign()	JWT generate karta hai
bcrypt.hash()	Password hash karta hai
bcrypt.compare()	Password verify karta hai
Ek important distinction:

Authentication: User kaun hai?

Authorization: User kya kar sakta hai?

Example:
- Authentication: Raj logged in hai.
- Authorization: Raj admin dashboard access kar sakta hai ya nahi.
Ye difference next challenge mein kaam aayega.
Day 15 – Challenge 2: Refresh Token Rotation 🔄
Ab ek realistic production scenario.

Tumhari application mein:
- Access token validity: 15 minutes.
- Refresh token validity: 7 days.
- Access token expire hone par frontend refresh API call karta hai.
- Backend new access token issue karta hai.
Backend – refreshController.js
const jwt = require("jsonwebtoken");

const refreshTokens = new Set();

async function refresh(req, res) {
  const { refreshToken } = req.body;

  if (!refreshToken) {
    return res.status(401).json({
      message: "Refresh token missing"
    });
  }

  try {
    const decoded = jwt.decode(refreshToken);

    if (!refreshTokens.has(refreshToken)) {
      return res.status(403).json({
        message: "Refresh token revoked"
      });
    }

    const newAccessToken = jwt.sign(
      { id: decoded.id, role: decoded.role },
      process.env.ACCESS_SECRET
    );

    res.json({
      accessToken: newAccessToken
    });

  } catch (error) {
    res.status(403).json({
      message: "Invalid refresh token"
    });
  }
}

module.exports = { refresh };
Frontend – api.ts
let accessToken = localStorage.getItem("accessToken");

async function apiRequest(url: string) {
  let response = await fetch(url, {
    headers: {
      Authorization: `Bearer ${accessToken}`
    }
  });

  if (response.status === 401) {
    const refreshToken = localStorage.getItem("refreshToken");

    const refreshResponse = await fetch("/api/auth/refresh", {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify({ refreshToken })
    });

    const data = await refreshResponse.json();

    accessToken = data.accessToken;
    localStorage.setItem("accessToken", accessToken);

    response = await fetch(url, {
      headers: {
        Authorization: `Bearer ${accessToken}`
      }
    });
  }

  return response;
}
Your Tasks 🧠
Identify these 10 potential bugs:
1. Refresh endpoint mein jwt.decode() kyun dangerous hai?
2. Refresh token ki signature aur expiry kaise verify karoge?
3. Refresh token ko database mein store karna better kyun hai?
4. New refresh token generate na karne se kya problem hai?
5. Refresh token rotation kya hota hai?
6. Agar stolen refresh token reuse hota hai to kya karna chahiye?
7. Access token generate karte waqt expiresIn missing hone ka kya risk hai?
8. Frontend mein refresh request fail hone par kya hona chahiye?
9. Agar ek saath 5 API requests ka access token expire ho jaye, to kya problem aa sakti hai?
10. localStorage mein refresh token store karne ka security risk kya hai?
Bonus: Backend aur frontend dono ka corrected code likho.

Pehle apna analysis do. Is baar focus sirf code fix karna nahi, balki token lifecycle aur security samajhna hai. 💪
new Set() kya hai?
Set JavaScript ka built-in collection hai jisme sirf unique values hoti hain (duplicate nahi). Array jaisa samjho, par:

js
const s = new Set();
s.add("abc");      // add karo
s.has("abc");      // true/false: hai ya nahi (fast check)
s.delete("abc");   // hata do
Yahan refreshTokens Set mein valid refresh tokens ki list rakhi hai. Logout ya revoke par token delete kar dete hain, to wo dobara kaam nahi karta.

Limitation: ye sirf server ki memory mein hai. Server restart hua to sab tokens gayi, aur multiple servers par share nahi hoga. Isliye real project mein database use hota hai (point 3). Seekhne ke liye Set theek hai.
10 Bugs
1. jwt.decode() dangerous kyun?
Ye signature verify nahi karta. Attacker fake token bana ke bhej sakta hai. Yahan Set check bachata hai, lekin decode ka data (id, role) bina verify kiye trust ho raha hai. jwt.verify use karo.

2. Signature aur expiry verify kaise?
jwt.verify(refreshToken, process.env.REFRESH_SECRET). Ye signature check karta hai aur exp ho to expiry bhi. Fail par error throw karta hai. Refresh token ke liye alag secret (REFRESH_SECRET) rakho, access wale se different.

3. Database mein store karna better kyun?
Memory ka Set restart par khali ho jata hai, aur kai servers par alag-alag hota hai. Database mein token persist rehta hai, user-wise track kar sakte ho (kis device ka token), aur revoke/expire manage ho jata hai.

4. New refresh token na dene ki problem?
Ek hi refresh token bar-bar use hota rehta hai. Chori ho jaye to attacker uske expire hone tak naye access tokens banata rahega, aur tumhe pata bhi nahi chalega.

5. Refresh token rotation kya hai?
Har refresh par purana refresh token delete karke naya issue karna. Matlab ek token sirf ek baar use ho sakta hai.

6. Stolen token reuse ho to?
Rotation ke baad agar koi purana (already used) token bheje, to samjho kuch gadbad hai (ya user ne, ya attacker ne use kiya). Safe action: us user ke saare refresh tokens revoke karo aur dobara login karwao.

7. Access token mein expiresIn missing ka risk?
Access token kabhi expire nahi hoga. Chori hua token hamesha kaam karega, aur refresh token ka poora point (short-lived access token) khatam ho jata hai. { expiresIn: "15m" } lagao.

8. Refresh fail hone par frontend?
Abhi code data.accessToken undefined hone par bhi "undefined" save kar deta hai. Fail hone par: dono tokens localStorage se hatao aur user ko login page par bhejo.

9. 5 requests ek saath expire ho jayein to?
Paanchon 401 pakadengi aur paanchon refresh call karengi. Rotation ke saath pehli kaam karegi, baaki 4 purana token bhejengi aur fail (ya security alarm trigger). Fix: ek hi refresh promise share karo, baaki uska wait karein.

10. localStorage ka risk?
Agar site par kahin bhi XSS (malicious script) chal gaya, to wo localStorage padh ke tokens chura sakta hai. Behtar: refresh token httpOnly cookie mein rakho (JavaScript padh nahi sakti). Seekhne ke liye localStorage chalega, bas risk pata hona chahiye.
Bonus: Corrected code (simple rakha hai)
Backend: refreshController.js

js
const jwt = require("jsonwebtoken");

const refreshTokens = new Set(); // login par yahan add hoga (neeche note dekho)

function refresh(req, res) {
  const { refreshToken } = req.body;

  if (!refreshToken) {
    return res.status(401).json({ message: "Refresh token missing" });
  }

  if (!refreshTokens.has(refreshToken)) {
    return res.status(403).json({ message: "Refresh token revoked" });
  }

  try {
    const decoded = jwt.verify(refreshToken, process.env.REFRESH_SECRET);

    // rotation: purana hatao
    refreshTokens.delete(refreshToken);

    const payload = { id: decoded.id, role: decoded.role };

    const newAccessToken = jwt.sign(payload, process.env.ACCESS_SECRET, {
      expiresIn: "15m"
    });

    const newRefreshToken = jwt.sign(payload, process.env.REFRESH_SECRET, {
      expiresIn: "7d"
    });

    refreshTokens.add(newRefreshToken);

    return res.json({
      accessToken: newAccessToken,
      refreshToken: newRefreshToken
    });
  } catch (error) {
    refreshTokens.delete(refreshToken);
    return res.status(403).json({ message: "Invalid or expired refresh token" });
  }
}

module.exports = { refresh, refreshTokens };
Note: login mein access token ke saath refresh token bhi banake refreshTokens.add(...) karna hoga, isliye refreshTokens export kiya hai.

Frontend: api.ts

ts
let refreshPromise: Promise<boolean> | null = null;

async function refreshTokens(): Promise<boolean> {
  const refreshToken = localStorage.getItem("refreshToken");
  if (!refreshToken) return false;

  const res = await fetch("/api/auth/refresh", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ refreshToken })
  });

  if (!res.ok) return false;

  const data = await res.json();
  localStorage.setItem("accessToken", data.accessToken);
  localStorage.setItem("refreshToken", data.refreshToken);
  return true;
}

async function apiRequest(url: string) {
  const makeRequest = () =>
    fetch(url, {
      headers: {
        Authorization: `Bearer ${localStorage.getItem("accessToken")}`
      }
    });

  let response = await makeRequest();

  if (response.status === 401) {
    // sab requests ek hi refresh ka wait karein
    if (!refreshPromise) {
      refreshPromise = refreshTokens().finally(() => {
        refreshPromise = null;
      });
    }

    const success = await refreshPromise;

    if (!success) {
      localStorage.removeItem("accessToken");
      localStorage.removeItem("refreshToken");
      window.location.href = "/login";
      return response;
    }

    response = await makeRequest();
  }

  return response;
}
Raj, excellent work! 🔥 Is challenge mein tumne sirf JWT concepts nahi, balki token lifecycle, session management aur concurrent requests bhi understand kiye.

Pehle tumhare concepts review karte hain, phir corrected code mein kuch important security issues dekhenge.
1. Set explanation
Bilkul correct. ✅

Tumne Set ke important methods samjhe:
- .add() – value add karta hai.
- .has() – value exist karti hai ya nahi check karta hai.
- .delete() – value remove karta hai.
Ek additional concept:
const tokens = new Set();

tokens.add("token1");
tokens.add("token1");

console.log(tokens.size); // 1
Duplicate values automatically ignore ho jaati hain.

Aur tumhari limitation wali explanation bhi correct hai: production mein persistent storage chahiye.
2. Ten bugs review
Question	Result
Q1 – Decode vulnerability	✅
Q2 – Verify signature and expiry	✅
Q3 – Database storage	✅
Q4 – Missing rotation	✅
Q5 – Token rotation	✅
Q6 – Token reuse detection	✅
Q7 – Access token expiry	✅
Q8 – Refresh failure	✅
Q9 – Concurrent refresh requests	✅
Q10 – localStorage security	✅
All 10 concepts correct. 🎯
3. Backend code review
Tumhara implementation learning purpose ke liye achha hai, lekin kuch important problems hain.
⚠️ Bug 1: Token delete karne ka order
Tumne:
refreshTokens.delete(refreshToken);

const newAccessToken = jwt.sign(...);
const newRefreshToken = jwt.sign(...);
Likha hai.

Suppose new token generate karte waqt error aa gaya.

Purana token delete ho chuka hai, lekin new token issue nahi hua.

User ka session unnecessarily invalid ho jayega.

Better approach: token verification ke baad new tokens generate karo, phir rotation ko atomic operation ki tarah handle karo.

Database-based implementation mein transaction ya conditional token update use kar sakte ho.
⚠️ Bug 2: Reuse detection incomplete hai
Tumhara code:
if (!refreshTokens.has(refreshToken)) {
  return res.status(403).json({
    message: "Refresh token revoked"
  });
}
Yahan ek important problem hai.

Suppose:
1. User refresh token A use karta hai.
2. Server token A delete karke B issue karta hai.
3. Attacker stolen token A dobara use karta hai.
4. Server ko pata chalta hai ki A valid set mein nahi hai.
Lekin server ko ye distinguish karna chahiye ki token:
- Expired tha?
- Revoked tha?
- Pehle successfully use ho chuka tha?
Better production design: Refresh Token Families

Har login session ki ek family hoti hai.

Example:
Family 1
  ├── Token A (used)
  ├── Token B (used)
  └── Token C (active)
Agar Token A dobara use hota hai, to us family ke active tokens revoke kar sakte ho.

Dhyan rahe: concurrent legitimate refresh requests bhi reuse detection trigger kar sakti hain. Isliye frontend single-flight ke saath backend atomic rotation bhi zaroori hai.
⚠️ Bug 3: Refresh token storage
Raw refresh tokens database mein store karne ke bajaye unka cryptographic hash store karna better hai.

Example:
const crypto = require("crypto");

const tokenHash = crypto
  .createHash("sha256")
  .update(refreshToken)
  .digest("hex");
Database mein hash store karo aur incoming token ka hash compare karo.

Isse database leak hone par raw refresh tokens directly expose nahi honge.
4. Frontend code review
Tumne refreshPromise ka use bahut achhe se kiya.
let refreshPromise: Promise<boolean> | null = null;
Ye Single-Flight Pattern hai.

Example:
Request A → 401 ─┐
Request B → 401 ─┼── One refresh request
Request C → 401 ─┘
                     ↓
                New tokens
                     ↓
             Retry all requests
Good implementation! ✅
⚠️ Important improvements
1. Refresh function mein error handling missing hai

Agar refresh endpoint network error de:
const res = await fetch(...);
Promise reject ho jayega.

Tumhare apiRequest() mein bhi rejection propagate ho sakta hai.

Refresh function mein try/catch add karo aur failure par false return karo.

2. Response validation missing hai

Abhi:
localStorage.setItem("accessToken", data.accessToken);
Agar backend malformed response bheje, to invalid values store ho sakti hain.

Zod se validate karna better hai.

3. Retry protection

Tumne retry sirf ek baar kiya hai, jo correct hai.

Lekin retry ke baad agar phir 401 aaye, to user ko login karwana chahiye.

4. Request headers

Tumhara retry:
fetch(url, {
  headers: {
    Authorization: `Bearer ${localStorage.getItem("accessToken")}`
  }
});
Original request ke headers, method aur body preserve nahi karta.

Real API helper mein original RequestInit preserve karna zaroori hai.
5. Aaj ke important takeaways
Concept	Meaning
Refresh Token	New access token generate karne ke liye
Rotation	Har refresh par naya refresh token
Reuse Detection	Previously used token dobara detect karna
Token Family	Ek login session ke related refresh tokens
Single-Flight	Multiple requests ke liye ek refresh operation
HttpOnly Cookie	JavaScript se directly inaccessible cookie
Token Hashing	Database mein raw token ke bajaye hash store karna
Ek important security distinction: HttpOnly cookies XSS ke through token reading ko prevent karti hain, lekin XSS ke through authenticated actions ko completely prevent nahi karti. Cookies ke saath CSRF protection aur appropriate SameSite settings bhi important hain.
🎉 Challenge 2 Completed!
Tumhari authentication debugging progressively better ho rahi hai.
Next: Challenge 3 – Role-Based Access Control (RBAC)
Ismein hum debug karenge:
- Admin route normal user access kar raha hai.
- JWT mein stale role information.
- Frontend protected routes bypass.
- Backend authorization missing.
- User apne role ko manipulate kar raha hai.
Abhi ek important baat: Authentication aur authorization alag security layers hain. Frontend route protection kabhi bhi backend authorization ka replacement nahi hai.

Jab ready ho, Challenge 3 shuru karenge. 💪
code do
Chalo Raj! 🔥 Day 15 – Challenge 3: Role-Based Access Control (RBAC)
Scenario
Ek blogging application mein 3 roles hain:
- user – blogs read/create kar sakta hai.
- editor – blogs edit kar sakta hai.
- admin – sab kuch manage kar sakta hai.
Lekin application mein authorization bugs hain.
1. authMiddleware.js
const jwt = require("jsonwebtoken");

function authenticate(req, res, next) {
  const token = req.headers.authorization?.split(" ")[1];

  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);

    req.user = decoded;
    next();

  } catch (error) {
    res.status(401).json({ message: "Unauthorized" });
  }
}

module.exports = authenticate;
2. roleMiddleware.js
function authorize(allowedRoles) {
  return (req, res, next) => {
    if (allowedRoles.includes(req.user.role)) {
      next();
    }

    res.status(403).json({
      message: "Access denied"
    });
  };
}

module.exports = authorize;
3. blogRoutes.js
const express = require("express");
const authenticate = require("../middleware/authMiddleware");
const authorize = require("../middleware/roleMiddleware");

const router = express.Router();

router.get("/blogs", (req, res) => {
  res.json({ message: "All blogs" });
});

router.post(
  "/blogs",
  authenticate,
  authorize(["user", "editor", "admin"]),
  (req, res) => {
    res.json({ message: "Blog created" });
  }
);

router.put(
  "/blogs/:id",
  authenticate,
  authorize(["editor", "admin"]),
  (req, res) => {
    res.json({ message: "Blog updated" });
  }
);

router.delete(
  "/blogs/:id",
  authenticate,
  authorize(["admin"]),
  (req, res) => {
    res.json({ message: "Blog deleted" });
  }
);

module.exports = router;
4. loginController.js
const jwt = require("jsonwebtoken");

function login(req, res) {
  const user = users.find(u => u.email === req.body.email);

  if (!user) {
    return res.status(401).json({ message: "Invalid credentials" });
  }

  const token = jwt.sign(
    {
      id: user.id,
      role: user.role
    },
    process.env.JWT_SECRET,
    { expiresIn: "15m" }
  );

  res.json({ token });
}

module.exports = login;
5. ProtectedRoute.tsx
import { Navigate } from "react-router-dom";

interface Props {
  children: React.ReactNode;
  allowedRoles: string[];
}

function ProtectedRoute({ children, allowedRoles }: Props) {
  const token = localStorage.getItem("accessToken");

  if (!token) {
    return <Navigate to="/login" />;
  }

  const payload = JSON.parse(
    atob(token.split(".")[1])
  );

  if (!allowedRoles.includes(payload.role)) {
    return <Navigate to="/unauthorized" />;
  }

  return <>{children}</>;
}

export default ProtectedRoute;
🧠 Your Tasks – Identify 12 Bugs
1. authenticate mein missing token ka handling kahan hai?
2. Invalid token par return kyun zaroori hai?
3. roleMiddleware mein kya double-response bug hai?
4. req.user.role ko directly trust karne mein kya risk hai?
5. JWT ka role outdated ho sakta hai? Kaise?
6. Kya normal user frontend se apna role admin bana sakta hai?
7. ProtectedRoute mein jwt.decode() jaisa logic use karna safe hai?
8. Backend mein role authorization kyun compulsory hai?
9. GET /blogs route mein authentication missing hone ka kya implication hai?
10. User ka role database se verify karna kab useful hai?
11. Admin apne role ko frontend se hide kar de, kya ye security hai?
12. Kya user apne blog ko delete kar sakta hai sirf admin role check karke?
Bonus Challenge
Corrected versions likho:
- authMiddleware.js
- roleMiddleware.js
- blogRoutes.js
- ProtectedRoute.tsx
Important: Pehle khud bugs identify karna. Main tumhara code review karunga; direct solution nahi dunga. 💪
1. Missing token ka handling kahan hai?
Kahin nahi. Token na ho to token undefined hota hai, jwt.verify(undefined, ...) error throw karta hai aur catch generic "Unauthorized" bhej deta hai. Kaam to ho jata hai, par clear check nahi hai, aur header ka format (Bearer ...) bhi validate nahi ho raha. Pehle hi if (!token) return res.status(401)... lagao.

2. Invalid token par return kyun zaroori?
Is code mein catch ke baad function khatam ho jata hai, to yahan abhi crash nahi hoga. Lekin return ek achhi aadat hai: jaise hi koi kaam badhega (catch ke baad logging, extra code), bina return ke code aage chal kar double response ya next() tak pahunch sakta hai. Pichle exercises wala bug yahi tha, isliye hamesha return res.status(...) likho.

3. roleMiddleware mein double-response bug
Ye sabse bada bug hai. next() call hone ke baad bhi code aage chalta hai aur res.status(403).json(...) bhi chal jata hai. Allowed role wale user ke liye bhi "Cannot set headers after they are sent" error aata hai, aur kabhi-kabhi 403 pehle chala jata hai. Fix: return next();.

4. req.user.role ko directly trust karne ka risk?
Role token se aa raha hai, database se nahi. Token valid hai (signature sahi) to bhi uska data purana ho sakta hai (point 5). Aur agar kabhi jwt.decode jaisi galti ho gayi, to attacker apna role khud likh sakta hai. Ye bhi dhyan rahe ki req.user undefined ho sakta hai agar authorize bina authenticate ke lag gaya, to crash hoga.

5. JWT ka role outdated kaise ho sakta hai?
Token login par ban jata hai aur 15 min tak valid rehta hai. Agar beech mein admin ne kisi user ko admin se user bana diya (ya ban kar diya), to uske purane token mein abhi bhi role: "admin" hi hai. Token expire hone tak wo admin ki tarah kaam karta rahega.

6. Kya user frontend se apna role admin bana sakta hai?
Frontend par wo kuch bhi badal sakta hai (localStorage edit, devtools), isliye UI mein haan, wo ProtectedRoute ko bypass kar sakta hai. Lekin token ko wo sign nahi kar sakta kyunki secret sirf server ke paas hai, to backend jwt.verify fail kar dega. Isi liye asli security backend par hai.

7. ProtectedRoute mein decode wala logic safe hai?
Safe nahi, aur ye sirf UI convenience hai. atob sirf payload padhta hai, signature verify nahi karta (frontend ke paas secret hota hi nahi). Koi bhi fake token localStorage mein daal ke ye check pass kar sakta hai. Isse sirf user ko sahi page dikhane ke liye use karo, security ke liye nahi. Ek aur bug: token malformed ho to JSON.parse(atob(...)) crash kar dega, isliye try/catch chahiye.

8. Backend mein role authorization compulsory kyun?
Kyunki frontend user ke control mein hota hai. Koi bhi Postman ya curl se seedha API hit kar sakta hai, frontend ko bypass karke. Jo check backend par nahi hai, wo check hai hi nahi.

9. GET /blogs par authentication missing ka implication?
Ye public route hai, to koi bhi bina login ke sab blogs padh sakta hai. Agar blogs public hone chahiye (jaise blog website) to theek hai. Agar private/draft content bhi isme aata hai, to leak hoga. Ye business decision hai: sochna padega ki kya public hai. Rate limiting bhi lagani chahiye taaki scraping na ho.

10. Role database se verify karna kab useful?
Jab action sensitive ho (delete, payment, admin panel), ya jab role turant badalna zaroori ho (user ban, role downgrade). Tab har request par User.findById(req.user.id) se fresh role lo. Trade-off: har request par DB call, to sab routes par nahi, sirf sensitive par.

11. Admin frontend se role hide kar de, kya security hai?
Nahi. Ye sirf UI hiding hai. Attacker button dekhe ya na dekhe, wo API URL guess karke ya network tab se dekh ke seedha call kar sakta hai. Security backend authorization se aati hai.

12. Kya sirf admin role check karke user apna blog delete kar sakta hai?
Nahi. Abhi sirf admin delete kar sakta hai, to normal user apna blog bhi delete nahi kar sakta. Aur agar user ko bhi allow kar do, to wo dusre ka blog bhi delete kar dega, kyunki sirf role check ho raha hai, ownership nahi. Isko kehte hain ownership check: blog ka authorId === req.user.id hona chahiye, ya role admin ho.

Ek aur bug jo list mein nahi tha: loginController mein password check hi nahi hai. Sirf email se login ho jata hai. Ye bhi fix karna hoga.
Corrected Code (simple)
authMiddleware.js

js
const jwt = require("jsonwebtoken");

function authenticate(req, res, next) {
  const authHeader = req.headers.authorization;

  if (!authHeader || !authHeader.startsWith("Bearer ")) {
    return res.status(401).json({ message: "Token missing" });
  }

  const token = authHeader.split(" ")[1];

  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    return next();
  } catch (error) {
    return res.status(401).json({ message: "Unauthorized" });
  }
}

module.exports = authenticate;
roleMiddleware.js

js
function authorize(allowedRoles) {
  return (req, res, next) => {
    if (!req.user || !allowedRoles.includes(req.user.role)) {
      return res.status(403).json({ message: "Access denied" });
    }
    return next();
  };
}

module.exports = authorize;
blogRoutes.js

js
const express = require("express");
const authenticate = require("../middleware/authMiddleware");
const authorize = require("../middleware/roleMiddleware");

const router = express.Router();

// Public: sabko dikhna hai
router.get("/blogs", (req, res) => {
  res.json({ message: "All blogs" });
});

router.post(
  "/blogs",
  authenticate,
  authorize(["user", "editor", "admin"]),
  (req, res) => {
    res.json({ message: "Blog created" });
  }
);

router.put(
  "/blogs/:id",
  authenticate,
  authorize(["editor", "admin"]),
  (req, res) => {
    res.json({ message: "Blog updated" });
  }
);

// Delete: admin, ya blog ka owner
router.delete("/blogs/:id", authenticate, (req, res) => {
  const blog = blogs.find(b => b.id === req.params.id); // apna data source

  if (!blog) {
    return res.status(404).json({ message: "Blog not found" });
  }

  const isOwner = blog.authorId === req.user.id;
  const isAdmin = req.user.role === "admin";

  if (!isOwner && !isAdmin) {
    return res.status(403).json({ message: "Access denied" });
  }

  return res.json({ message: "Blog deleted" });
});

module.exports = router;
Delete route mein authorize hata kar ownership check seedha likha hai, kyunki yahan rule "role" ka nahi, "role ya owner" ka hai. Ye simple rakhne ka sabse saaf tareeka hai.

ProtectedRoute.tsx

tsx
import { Navigate } from "react-router-dom";

interface Props {
  children: React.ReactNode;
  allowedRoles: string[];
}

function ProtectedRoute({ children, allowedRoles }: Props) {
  const token = localStorage.getItem("accessToken");

  if (!token) {
    return <Navigate to="/login" />;
  }

  let role = "";

  try {
    const payload = JSON.parse(atob(token.split(".")[1]));
    role = payload.role;
  } catch (error) {
    // token kharab hai
    return <Navigate to="/login" />;
  }

  if (!allowedRoles.includes(role)) {
    return <Navigate to="/unauthorized" />;
  }

  return <>{children}</>;
}

export default ProtectedRoute;
Raj, excellent! 🔥 Is challenge mein tumne ek important security concept identify kiya: RBAC aur Ownership Authorization alag cheezein hain.

Tumhara analysis technically strong hai. Chalo review karte hain.
1. Bug identification review
Question	Result
Q1 – Missing token handling	✅
Q2 – Return after error	✅
Q3 – Double response	✅
Q4 – Trusting JWT role	✅
Q5 – Stale JWT role	✅
Q6 – Frontend role manipulation	✅
Q7 – Frontend token decoding	✅
Q8 – Backend authorization	✅
Q9 – Public GET route	✅
Q10 – Database role verification	✅
Q11 – Hiding admin UI	✅
Q12 – Ownership authorization	✅
12/12 correct. 🎯

Extra bug bhi identify kiya:
Login controller mein password verification missing hai.

Bilkul correct!
2. Backend code review
✅ authMiddleware.js
Tumhara implementation correct hai.
if (!authHeader || !authHeader.startsWith("Bearer ")) {
  return res.status(401).json({ message: "Token missing" });
}
Ek improvement: malformed header aur missing token ke error messages alag rakh sakte ho.

Also, JWT_SECRET startup par validate hona chahiye.
✅ roleMiddleware.js
Correct implementation:
if (!req.user || !allowedRoles.includes(req.user.role)) {
  return res.status(403).json({ message: "Access denied" });
}
Yahan ek important distinction:
- 401 Unauthorized: User authenticated nahi hai.
- 403 Forbidden: User authenticated hai, lekin permission nahi hai.
Example:

Raj logged out → 401.

Raj logged in hai, lekin admin route access kar raha hai → 403.
⚠️ blogRoutes.js
Tumhara ownership logic correct hai:
const isOwner = blog.authorId === req.user.id;
const isAdmin = req.user.role === "admin";

if (!isOwner && !isAdmin) {
  return res.status(403).json({ message: "Access denied" });
}
Lekin production mein do improvements:

1. Database ID comparison

Mongoose mein authorId ObjectId ho sakta hai aur req.user.id string.

Direct comparison:
blog.authorId === req.user.id
False return kar sakta hai.

Better:
blog.authorId.toString() === req.user.id
2. Actual deletion missing hai

Tumhara code permission check karta hai, lekin database se blog delete nahi karta.

Permission verify hone ke baad:
await Blog.findByIdAndDelete(req.params.id);
3. ProtectedRoute.tsx review
Tumne correctly identify kiya ki frontend token decoding sirf UI convenience hai.

Lekin ek subtle issue hai.
const payload = JSON.parse(atob(token.split(".")[1]));
JWT payload Base64URL encoded hota hai. atob() directly har Base64URL payload decode nahi kar sakta.

Base64URL mein:
- - ki jagah +
- _ ki jagah /
- Padding missing ho sakti hai.
Isliye decoding ke liye proper Base64URL conversion chahiye.

Aur yaad rakho:

Frontend ProtectedRoute security boundary nahi hai. Backend par har protected API request ki authentication aur authorization verify honi chahiye.
4. Important concept: RBAC vs Ownership
Ye concept real-world applications mein bahut important hai.
Authorization	Example
Role-based	Admin delete kar sakta hai
Ownership-based	User apna blog edit kar sakta hai
Combined	Admin ya blog owner delete kar sakta hai
Example:
const canDelete =
  req.user.role === "admin" ||
  blog.authorId.toString() === req.user.id;
Is approach ko resource-level authorization bhi kaha jata hai.
5. Ek advanced security concept
IDOR – Insecure Direct Object Reference
Maan lo tumhari API hai:
DELETE /api/blogs/123
Raj apna blog delete kar sakta hai.

Lekin agar Raj URL mein kisi doosre user ka blog ID daal de:
DELETE /api/blogs/456
Aur backend ownership check nahi karta, toh Raj doosre user ka blog delete kar sakta hai.

Ye IDOR vulnerability hai.

Iska solution sirf frontend mein button hide karna nahi, backend par resource ownership verify karna hai.
🎉 Challenge 3 Completed!
Tumhari progress achhi hai. Ab tum authentication, token lifecycle aur authorization ke beech difference samajh rahe ho.
Next: Challenge 4 – Password Reset Vulnerabilities 🔐
Ismein hum debug karenge:
- Password reset token generation.
- Token expiry.
- Token reuse vulnerability.
- Email enumeration.
- Password reset API security.
- Old sessions invalidate karna.
Jab ready ho, bolna "Next challenge". 💪
next
🔥 Day 15 – Challenge 4: Password Reset Vulnerabilities
Raj, aaj hum Forgot Password / Reset Password flow debug karenge.
🧩 Scenario
Ek application mein user apna password bhool jaata hai. Backend email par reset link bhejta hai. Lekin implementation mein kuch security bugs hain.
1. authController.js
const User = require("../models/User");
const bcrypt = require("bcrypt");
const crypto = require("crypto");

// Request password reset
const forgotPassword = async (req, res) => {
  const { email } = req.body;

  const user = await User.findOne({ email });

  if (!user) {
    return res.status(404).json({
      message: "User not found"
    });
  }

  const resetToken = Math.random().toString(36).substring(2);

  user.resetToken = resetToken;
  user.resetTokenExpiry = null;

  await user.save();

  const resetLink = `https://example.com/reset-password?token=${resetToken}`;

  await sendEmail(user.email, resetLink);

  res.json({
    message: "Password reset email sent"
  });
};


// Reset password
const resetPassword = async (req, res) => {
  const { token, newPassword } = req.body;

  const user = await User.findOne({
    resetToken: token
  });

  if (!user) {
    return res.status(400).json({
      message: "Invalid token"
    });
  }

  user.password = newPassword;

  user.resetToken = token;

  await user.save();

  res.json({
    message: "Password updated successfully"
  });
};

module.exports = {
  forgotPassword,
  resetPassword
};
2. User.js Model
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema({
  email: String,
  password: String,

  resetToken: String,
  resetTokenExpiry: Date
});

module.exports = mongoose.model("User", userSchema);
🎯 Your Tasks
Code ko carefully debug karo aur identify karo:
1. Reset token generation mein kya security issue hai?
2. Database mein raw reset token store karna safe hai?
3. Reset token expiry ka kya issue hai?
4. Kya API se pata chal sakta hai ki email registered hai ya nahi?
5. Kya ek reset token multiple times use ho sakta hai?
6. Password update karte waqt kya missing hai?
7. Password reset ke baad existing login sessions ka kya hona chahiye?
8. Email sending fail ho jaaye toh kya problem ho sakti hai?
9. Is endpoint par rate limiting kyun important hai?
10. Reset token ko URL mein bhejne ke kya risks hain?
Bonus: Production-level secure password reset flow kaise design karoge?

Pehle khud code analyze karo. Main tumhare answers review karunga aur jahan zaroorat hogi hints dunga. 💪
10 Bugs
1. Reset token generation ka security issue
Math.random() cryptographically secure nahi hai. Iska output predict kiya ja sakta hai, aur .toString(36).substring(2) se token chhota bhi ban jata hai (sirf ~10-11 characters). Attacker guess karke kisi ka bhi account le sakta hai. Fix: crypto.randomBytes(32).toString("hex"). Tumne crypto import already kiya hai, bas use nahi kiya.

2. Raw token DB mein store karna safe hai?
Nahi. Agar database leak hua (ya kisi ne DB padh liya), to saare active reset tokens mil jayenge aur attacker seedha reset link bana lega. Fix: DB mein token ka hash rakho (crypto.createHash("sha256")), user ko raw token email mein bhejo. Verify karte waqt aaya hua token hash karke compare karo. Bilkul password jaisa idea.

3. Token expiry ka issue
resetTokenExpiry = null set ho raha hai, matlab token kabhi expire nahi hota. Aur resetPassword mein expiry check hi nahi hai. Fix: Date.now() + 15 * 60 * 1000 (15 min) set karo, aur query mein resetTokenExpiry: { $gt: Date.now() } lagao.

4. Email registered hai ya nahi, API se pata chalta hai?
Haan. Email na ho to 404 "User not found", ho to 200 "email sent". Attacker isse user enumeration kar sakta hai (kaun se emails registered hain). Fix: dono cases mein same response do: "Agar ye email registered hai to reset link bhej diya gaya hai."

5. Kya token multiple times use ho sakta hai?
Haan. resetPassword mein user.resetToken = token likha hai, yaani token clear hone ki jagah wapas wahi set ho raha hai. Link ek baar use hone ke baad bhi hamesha kaam karega. Fix: user.resetToken = undefined; user.resetTokenExpiry = undefined;.

6. Password update karte waqt kya missing hai?
Do badi cheezein:
- Hashing: user.password = newPassword plain text save kar raha hai. bcrypt.hash(newPassword, 10) use karo.
- Validation: newPassword missing ya weak (jaise "1") ho sakta hai. Minimum length (8+) check karo. Token ya password undefined ho to bhi handle karo (warna findOne({ resetToken: undefined }) kuch users match kar sakta hai, ye ek classic bug hai).
7. Reset ke baad existing sessions ka kya?
Purane sessions/tokens invalid hone chahiye. Agar kisi ne account hack kiya tha aur user ne password reset kiya, to attacker ka purana login chalta nahi rehna chahiye. Tumhare JWT setup (Day 1-2) mein ye aise kar sakte ho: user ke saare refresh tokens delete karo, aur user par passwordChangedAt field rakho. Auth middleware mein check karo ki token iat (issued at) us time se pehle ka na ho.

8. Email sending fail ho to?
Abhi sendEmail ka error handle nahi hai. Fail hua to unhandled rejection se request crash/hang ho sakti hai, ya DB mein token save ho gaya par user ko link mila hi nahi. Fix: try/catch lagao, fail par token DB se hata do aur generic error do. (Dhyan rahe, enumeration se bachne ke liye error bhi aisa na ho jo email ke exist hone ka hint de.)

9. Rate limiting kyun important?
Bina limit ke attacker:
- kisi ke inbox ko reset emails se spam kar sakta hai,
- tumhara email quota/paisa khatam kar sakta hai,
- resetPassword par token brute-force kar sakta hai.
Fix: express-rate-limit se IP/email par limit (jaise 5 requests per 15 min).

10. Token ko URL mein bhejne ke risks
URL browser history, server logs, proxy logs aur Referer header (reset page se kisi third-party link par click karne par) mein leak ho sakta hai. Mitigation: token short-lived aur single-use rakho, reset page par third-party scripts/links na do, Referrer-Policy: no-referrer lagao. Email link mein token zaroori hai, ye normal practice hai, bas upar wale safeguards ke saath.
Bonus bug: Model mein
User.js mein password: String ke saath koi required/`unique` nahi hai. email par unique: true aur required: true lagao, warna duplicate users ban sakte hain.
Corrected Code (simple)
User.js

js
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema({
  email: { type: String, required: true, unique: true },
  password: { type: String, required: true },

  resetToken: String,
  resetTokenExpiry: Date
});

module.exports = mongoose.model("User", userSchema);
passwordController.js

js
const User = require("../models/User");
const bcrypt = require("bcrypt");
const crypto = require("crypto");

function hashToken(token) {
  return crypto.createHash("sha256").update(token).digest("hex");
}

const forgotPassword = async (req, res) => {
  const { email } = req.body;

  // Hamesha same response (enumeration se bachne ke liye)
  const genericResponse = {
    message: "Agar ye email registered hai to reset link bhej diya gaya hai"
  };

  if (!email) {
    return res.status(400).json({ message: "Email required" });
  }

  try {
    const user = await User.findOne({ email });

    if (!user) {
      return res.json(genericResponse);
    }

    const resetToken = crypto.randomBytes(32).toString("hex");

    user.resetToken = hashToken(resetToken);              // DB mein hash
    user.resetTokenExpiry = Date.now() + 15 * 60 * 1000;  // 15 min
    await user.save();

    const resetLink = `https://example.com/reset-password?token=${resetToken}`; // email mein raw

    try {
      await sendEmail(user.email, resetLink);
    } catch (err) {
      user.resetToken = undefined;
      user.resetTokenExpiry = undefined;
      await user.save();
    }

    return res.json(genericResponse);
  } catch (error) {
    return res.status(500).json({ message: "Something went wrong" });
  }
};

const resetPassword = async (req, res) => {
  const { token, newPassword } = req.body;

  if (!token || !newPassword || newPassword.length < 8) {
    return res.status(400).json({ message: "Valid token and password (min 8 chars) required" });
  }

  try {
    const user = await User.findOne({
      resetToken: hashToken(token),
      resetTokenExpiry: { $gt: Date.now() }
    });

    if (!user) {
      return res.status(400).json({ message: "Invalid or expired token" });
    }

    user.password = await bcrypt.hash(newPassword, 10);

    // single-use: token clear karo
    user.resetToken = undefined;
    user.resetTokenExpiry = undefined;

    await user.save();

    // TODO: is user ke saare refresh tokens delete karo (purane sessions logout)

    return res.json({ message: "Password updated successfully" });
  } catch (error) {
    return res.status(500).json({ message: "Something went wrong" });
  }
};

module.exports = { forgotPassword, resetPassword };
Rate limiting (routes file mein)

js
const rateLimit = require("express-rate-limit");

const resetLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5
});

router.post("/forgot-password", resetLimiter, forgotPassword);
router.post("/reset-password", resetLimiter, resetPassword);
Raj, honestly, excellent work! 🔥 Tumne sirf 10 bugs identify nahi kiye, unke security implications aur practical fixes bhi explain kiye.

Day 15 ke ab tak ke challenges mein tumhari security understanding kaafi improve hui hai.
📊 Challenge 4 – Evaluation
Task	Evaluation
1. Secure token generation	✅ Correct
2. Hash reset token	✅ Correct
3. Token expiry	✅ Correct
4. User enumeration	✅ Correct
5. Single-use token	✅ Correct
6. Password hashing & validation	✅ Correct
7. Session invalidation	✅ Correct
8. Email failure handling	✅ Correct
9. Rate limiting	✅ Correct
10. URL token leakage	✅ Correct
Score: 10/10 🎯
🔍 Senior Developer Code Review
Tumhara corrected code good hai, lekin production-level implementation ke liye kuch important improvements hain.
1. Email failure handling
Tumne email fail hone par token clear kiya hai. Good.

Lekin ek issue hai:
catch (err) {
  user.resetToken = undefined;
  user.resetTokenExpiry = undefined;
  await user.save();
}
Agar token cleanup ke waqt database operation bhi fail ho jaye toh invalid state reh sakti hai.

Better approach:
- Email sending ko background job/queue se handle karna.
- Token expiry short rakhna.
- Failures ko properly log karna.
2. Rate limiting improvement
Tumhara limiter:
const resetLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5
});
Learning ke liye correct hai.

Production mein:
- IP-based rate limiting.
- Email/account-based rate limiting.
- Redis-backed shared limiter for multiple server instances.
3. Password validation improvement
newPassword.length < 8
Ye basic validation hai.

Lekin production mein password length ke saath:
- Maximum length bhi define karo.
- Input type validate karo.
- Password policy consistently apply karo.
4. Most important: Atomic token consumption
Tumhare code mein:
const user = await User.findOne({
  resetToken: hashToken(token),
  resetTokenExpiry: { $gt: Date.now() }
});
Uske baad password update hota hai.

Ek theoretical race condition hai: agar same reset token se do requests simultaneously aati hain, toh dono token valid read kar sakti hain.

Production mein atomic database operation/transaction se token consume karna better hai.
🧠 Aaj ke important concepts
Aaj tumne practically ye security concepts cover kiye:
1. Cryptographically secure random tokens.
2. Hashing reset tokens.
3. Token expiration.
4. User enumeration prevention.
5. Single-use tokens.
6. Password hashing.
7. Session invalidation.
8. Rate limiting.
9. Sensitive URL leakage.
10. Race conditions.
Ek important distinction: Password hashing aur reset-token hashing alag use cases hain. Passwords ke liye bcrypt/Argon2 jaise slow password-hashing algorithms use hote hain. High-entropy random reset tokens ke liye SHA-256 sufficient hai.
🏆 Day 15 Progress
Challenge	Topic	Status
1	JWT Authentication	✅
2	Refresh Token Rotation	✅
3	RBAC	✅
4	Password Reset Security	✅
5	Next Challenge	⏳
Challenge 4 completed!

Agla challenge hoga: Day 15 – Challenge 5: Real-World Authentication Security Audit.

Ismein hum multiple authentication vulnerabilities ko combine karke ek production-style backend debug karenge. 💪
okay shuru karo
Chalo Raj! 🔥 Day 15 ka final challenge shuru karte hain.
🏆 Day 15 – Challenge 5
Real-World Authentication Security Audit
🧩 Scenario
Tum ek production-level blogging application ka backend audit kar rahe ho.

Application mein:
- User registration/login.
- JWT authentication.
- Refresh tokens.
- Role-based authorization.
- Password change.
- Protected API routes.
Lekin developer ne authentication system mein kuch serious vulnerabilities chhod di hain.

Tumhara task hai inhe identify aur fix karna.
1. authMiddleware.js
const jwt = require("jsonwebtoken");

const authMiddleware = (req, res, next) => {
  const token = req.headers.authorization?.split(" ")[1];

  try {
    const decoded = jwt.decode(token);

    req.user = decoded;

    next();
  } catch (error) {
    res.status(401).json({
      message: "Unauthorized"
    });
  }
};

module.exports = authMiddleware;
2. loginController.js
const User = require("../models/User");
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");

const login = async (req, res) => {
  const { email, password } = req.body;

  const user = await User.findOne({ email });

  if (!user) {
    res.status(404).json({
      message: "User not found"
    });
  }

  const isValid = await bcrypt.compare(password, user.password);

  if (!isValid) {
    return res.status(401).json({
      message: "Invalid password"
    });
  }

  const accessToken = jwt.sign(
    {
      id: user._id,
      role: user.role
    },
    process.env.JWT_SECRET
  );

  res.json({ accessToken });
};

module.exports = login;
3. roleMiddleware.js
const allowRoles = (...roles) => {
  return (req, res, next) => {
    if (roles.includes(req.user.role)) {
      next();
    }

    res.status(403).json({
      message: "Access denied"
    });
  };
};

module.exports = allowRoles;
4. changePassword.js
const User = require("../models/User");
const bcrypt = require("bcrypt");

const changePassword = async (req, res) => {
  const { oldPassword, newPassword } = req.body;

  const user = await User.findById(req.user.id);

  const isValid = await bcrypt.compare(
    oldPassword,
    user.password
  );

  if (!isValid) {
    return res.status(401).json({
      message: "Incorrect password"
    });
  }

  user.password = await bcrypt.hash(newPassword, 10);

  await user.save();

  res.json({
    message: "Password changed"
  });
};

module.exports = changePassword;
🎯 Your Tasks – 15 Questions
Authentication
1. jwt.decode() ki jagah kya use hona chahiye aur kyun?
2. Missing token aur invalid token ko properly kaise handle karoge?
3. Login controller mein user not found hone par kya bug hai?
4. JWT mein expiresIn missing hone se kya risk hai?
5. JWT secret missing ya weak ho toh kya problem hogi?
Authorization
6. roleMiddleware mein double response kaise ho sakta hai?
7. Kya verified JWT ka role hamesha latest role hota hai?
8. Agar user ka role admin se normal user kar diya jaaye, toh purana token kya karega?
Password Security
9. Password change karne ke baad existing sessions ka kya hona chahiye?
10. newPassword validation mein kya-kya check karna chahiye?
Production Security
11. Login endpoint par rate limiting kyun important hai?
12. JWT payload mein sensitive information rakhna safe hai?
13. Authentication aur authorization mein kya difference hai?
14. Agar frontend se admin button hide kar diya, toh kya backend security sufficient hai?
15. Agar attacker kisi doosre user ka ID change karke uska private data access kar le, toh ise kya vulnerability kehte hain?
📌 Rules
- Pehle khud bugs identify karna.
- Har answer ke saath reason explain karna.
- Possible ho toh corrected code bhi likhna.
- Main tumhare answers ka senior developer ki tarah code review karunga.
Hint: Is challenge mein kuch bugs previous challenges se repeat honge, lekin kuch naye production-level security concepts bhi hain.

Let's debug! 🚀
Authentication
1. jwt.decode() ki jagah kya?
jwt.verify(token, process.env.JWT_SECRET). decode sirf payload padhta hai, signature check nahi karta, to attacker fake token (role: "admin") bana ke bhej sakta hai. verify signature aur expiry dono check karta hai.

2. Missing aur invalid token kaise handle karein?
Alag-alag checks:
- Header nahi hai ya Bearer  se start nahi hota: return res.status(401) "Token missing".
- jwt.verify fail (tampered/expired): catch mein return res.status(401). Expired ke liye error.name === "TokenExpiredError" se alag message do.
3. Login mein user not found ka bug
Do bugs hain:
- return missing hai, to 404 bhejne ke baad code aage chalta hai aur user.password par TypeError crash hota hai.
- 404 "User not found" aur 401 "Invalid password" alag messages hain, isse user enumeration hota hai (Day 4 wala). Dono cases mein ek hi message do: 401 "Invalid credentials".
4. expiresIn missing ka risk
Token kabhi expire nahi hoga. Chori hua token hamesha kaam karega. { expiresIn: "15m" } lagao.

5. Secret missing ya weak ho to?
Missing ho to jwt.sign error deta hai (login toot jata hai). Weak ho (jaise "secret123") to attacker brute-force karke secret nikal sakta hai aur khud valid tokens bana sakta hai. Fix: startup par check karo ki secret hai, aur lamba random secret rakho (crypto.randomBytes(64).toString("hex")).
Authorization
6. roleMiddleware mein double response
next() ke baad return nahi hai, to code aage chal kar res.status(403).json(...) bhi chala deta hai. Allowed user ke liye bhi "Cannot set headers after they are sent" error aata hai. Fix: return next();.

7. Kya verified JWT ka role hamesha latest hota hai?
Nahi. Role token banne ke time ka snapshot hai. Signature sahi hone ka matlab sirf itna hai ki token tampered nahi hai, ye nahi ki data abhi bhi sahi hai.

8. Admin se user banane par purana token?
Purana token expire hone tak role: "admin" ke saath kaam karta rahega. Isiliye short expiresIn, aur sensitive routes par DB se fresh role check (Day 3 ka point 10).
Password Security
9. Password change ke baad sessions?
Purane sessions invalid hone chahiye, kyunki ho sakta hai attacker ne already login kar rakha ho. Simple tareeka: user par passwordChangedAt field rakho, aur middleware mein check karo ki token ka iat us time se pehle ka to nahi. Refresh tokens bhi delete karo.

10. newPassword validation
- Missing / string na ho to reject.
- Minimum length (8+), max length bhi (bcrypt sirf pehle 72 bytes use karta hai).
- Purane password se different ho.
- Weak/common password ("12345678", "password") na ho (simple rakhna ho to length + letters/numbers ka mix).
Production Security
11. Login par rate limiting kyun?
Bina limit ke attacker lakhon passwords try kar sakta hai (brute force) ya leaked email-password list se (credential stuffing). express-rate-limit se IP par limit lagao, aur chaho to repeated failures par account temporarily lock karo.

12. JWT payload mein sensitive info?
Nahi. Payload encrypted nahi hota, sirf base64 hota hai, koi bhi padh sakta hai. Sirf id aur role jaisi zaroori cheezein rakho.

13. Authentication vs Authorization
- Authentication: "Tum kaun ho?" (login, token verify).
- Authorization: "Tum kya kar sakte ho?" (role, permission, ownership).
  Pehle authentication hota hai, phir authorization.
14. Frontend se admin button hide kiya, kya backend security sufficient?
Ye sawaal thoda ulta hai: button hide karna security hai hi nahi, sirf UI hai. Sufficient tab hoga jab backend har route par authenticate + authorize laga ho. Koi bhi Postman se seedha API hit kar sakta hai.

15. Doosre user ka ID badal ke uska data access karna?
IDOR (Insecure Direct Object Reference), aur ye Broken Access Control (OWASP Top 10 mein #1) ka hissa hai. Fix: ID request se mat lo, req.user.id (verified token se) use karo, ya ownership check karo (resource.ownerId === req.user.id).
Corrected Code (simple)
authMiddleware.js

js
const jwt = require("jsonwebtoken");

const authMiddleware = (req, res, next) => {
  const authHeader = req.headers.authorization;

  if (!authHeader || !authHeader.startsWith("Bearer ")) {
    return res.status(401).json({ message: "Token missing" });
  }

  const token = authHeader.split(" ")[1];

  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    return next();
  } catch (error) {
    const message =
      error.name === "TokenExpiredError" ? "Token expired" : "Unauthorized";
    return res.status(401).json({ message });
  }
};

module.exports = authMiddleware;
loginController.js

js
const User = require("../models/User");
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");

const login = async (req, res) => {
  const { email, password } = req.body;

  if (!email || !password) {
    return res.status(400).json({ message: "Email and password required" });
  }

  try {
    const user = await User.findOne({ email });

    // user na ho ya password galat, dono ka same message
    if (!user || !(await bcrypt.compare(password, user.password))) {
      return res.status(401).json({ message: "Invalid credentials" });
    }

    const accessToken = jwt.sign(
      { id: user._id, role: user.role },
      process.env.JWT_SECRET,
      { expiresIn: "15m" }
    );

    return res.json({ accessToken });
  } catch (error) {
    return res.status(500).json({ message: "Something went wrong" });
  }
};

module.exports = login;
roleMiddleware.js

js
const allowRoles = (...roles) => {
  return (req, res, next) => {
    if (!req.user || !roles.includes(req.user.role)) {
      return res.status(403).json({ message: "Access denied" });
    }
    return next();
  };
};

module.exports = allowRoles;
changePassword.js

js
const User = require("../models/User");
const bcrypt = require("bcrypt");

const changePassword = async (req, res) => {
  const { oldPassword, newPassword } = req.body;

  if (
    typeof oldPassword !== "string" ||
    typeof newPassword !== "string" ||
    newPassword.length < 8 ||
    newPassword.length > 64
  ) {
    return res.status(400).json({ message: "Password must be 8-64 characters" });
  }

  if (oldPassword === newPassword) {
    return res.status(400).json({ message: "New password must be different" });
  }

  try {
    const user = await User.findById(req.user.id);

    if (!user) {
      return res.status(404).json({ message: "User not found" });
    }

    const isValid = await bcrypt.compare(oldPassword, user.password);

    if (!isValid) {
      return res.status(401).json({ message: "Incorrect password" });
    }

    user.password = await bcrypt.hash(newPassword, 10);
    user.passwordChangedAt = new Date(); // purane tokens invalid karne ke liye

    await user.save();

    return res.json({ message: "Password changed" });
  } catch (error) {
    return res.status(500).json({ message: "Something went wrong" });
  }
};

module.exports = changePassword;
Raj! 🔥 This was a strong performance. Tumne Day 15 ke final challenge mein authentication, authorization aur production security ko achhe se connect kiya.

15/15 questions ke answers correct hain. Ab tumhare code ka senior-level review karte hain.
📊 Challenge 5 Evaluation
#	Concept	Result
1	JWT decode vs verify	✅
2	Missing/invalid token	✅
3	User enumeration	✅
4	Token expiration	✅
5	JWT secret security	✅
6	Middleware double response	✅
7	Stale JWT role	✅
8	Role downgrade	✅
9	Session invalidation	✅
10	Password validation	✅
11	Rate limiting	✅
12	JWT payload security	✅
13	Authentication vs Authorization	✅
14	Frontend vs backend security	✅
15	IDOR vulnerability	✅
Score: 15/15 🏆
🔍 Senior Developer Code Review
Tumhara corrected code mostly correct hai. Lekin kuch important improvements hain.
1. JWT Middleware – Algorithm Restriction
Tumne:
req.user = jwt.verify(token, process.env.JWT_SECRET);
Sahi hai.

Production mein explicitly algorithm restrict karna better hai:
req.user = jwt.verify(
  token,
  process.env.JWT_SECRET,
  { algorithms: ["HS256"] }
);
Isse server sirf expected signing algorithm accept karega.
2. Role Middleware – HTTP Status
Tumhare code mein:
if (!req.user || !roles.includes(req.user.role)) {
  return res.status(403).json({ message: "Access denied" });
}
Ek small improvement:
- req.user missing → 401 Unauthorized.
- User authenticated hai, lekin permission nahi → 403 Forbidden.
Dono situations ko distinguish karna chahiye.
3. Password Validation – 72 Bytes
Tumne maximum 64 characters rakhe hain.

Lekin bcrypt ki limitation 72 bytes hai, 72 characters nahi.

Example:
- English characters generally 1 byte.
- Kuch Unicode characters multiple bytes lete hain.
Isliye Buffer.byteLength(newPassword, "utf8") se byte length check karna better hai.
4. Password Change – Important Race Condition
Tumne:
user.password = await bcrypt.hash(newPassword, 10);
user.passwordChangedAt = new Date();

await user.save();
Ye basic implementation ke liye good hai.

Production mein concurrent password changes aur session revocation ko carefully handle karna padega.

Ek better architecture:
- Password update.
- Refresh-token revocation.
- Session invalidation.
- Audit logging.
In operations ko database transaction ke through coordinate kiya ja sakta hai.
5. passwordChangedAt Middleware
Sirf field save karne se old JWT automatically invalid nahi hota.

Authentication middleware mein additional check zaroori hai:
if (
  user.passwordChangedAt &&
  decoded.iat * 1000 < user.passwordChangedAt.getTime()
) {
  return res.status(401).json({
    message: "Session expired. Please login again."
  });
}
Note: decoded.iat seconds mein hota hai, jabki JavaScript timestamp milliseconds mein hota hai.
🏆 Day 15 Completed!
Tumne authentication security ke 5 major challenges complete kiye.
Challenge	Topic	Status
1	JWT Authentication	✅
2	Refresh Token Rotation	✅
3	RBAC	✅
4	Password Reset Security	✅
5	Authentication Security Audit	✅
🧠 Day 15 – Skills Acquired
Ab tumne practically ye concepts cover kar liye hain:
- JWT authentication and verification
- Access and refresh token rotation
- Token reuse detection
- RBAC and ownership authorization
- IDOR and broken access control
- Password hashing and reset security
- Session invalidation
- Rate limiting
- User enumeration prevention
- Race conditions in authentication
My assessment
Tumhari strongest improvement ye hai ki ab tum sirf code ka error nahi dekhte, balki ye bhi sochte ho:

"Agar attacker is code ko exploit kare toh kya ho sakta hai?"

Ye mindset backend security aur professional debugging dono ke liye important hai.

Next: Day 16 – Advanced React Debugging & Performance. 🚀

Agli session mein hum React ke rendering behavior, unnecessary re-renders, stale state aur performance-related bugs ko real-world scenarios ke through debug karenge.