📅 Day 7 — Debugging Workflow & Mixed Bug Hunt
Aaj ka focus hai: Ek developer ki tarah unknown bugs ko systematically debug karna.
Challenge 1 — Easy (JavaScript Logic + Debugging)
Ek shopping application ka code hai:
const products = [
    { id: 1, name: "Laptop", price: 50000, inStock: true },
    { id: 2, name: "Mouse", price: 500, inStock: false },
    { id: 3, name: "Keyboard", price: 1500, inStock: true }
];

function getAvailableProducts(products) {
    const availableProducts = [];

    products.forEach((product) => {
        if (product.inStock = true) {
            availableProducts.push(product);
        }
    });

    return availableProducts;
}

console.log(getAvailableProducts(products));
Expected Output
Sirf Laptop aur Keyboard return hone chahiye.
Actual Output
Teeno products return ho rahe hain.
Tumhare Tasks 🎯
1. Bug kis line mein hai?
2. = aur === mein kya difference hai?
3. Assignment operator ki wajah se original array ke objects par kya effect padega?
4. Bug fix karo.
5. Debugger ya console.log() use karke batao ki tum root cause kaise identify karoge.
Rules: Pehle khud investigate karo. Main abhi solution nahi dunga. Agar stuck hue toh progressive hints milenge. 💪
1. Bug kis line mein hai?
js
if (product.inStock = true) {
Yahan = (assignment) use hua hai, comparison nahi. Tum check nahi kar rahe ki inStock true hai ya nahi, balki inStock mein true daal rahe ho.
2. = vs ===
Operator	Kaam	Example	Result
=	Value assign karta hai	x = true	x ab true hai, expression ki value bhi true
===	Value aur type compare karta hai	x === true	true ya false
Important point: assignment expression apni assigned value ko hi return karta hai. Isliye if (product.inStock = true) ka matlab hai if (true), jo har product ke liye pass ho jaata hai. Isi wajah se teeno products return hue.
3. Original array ke objects par kya effect padega?
Yeh sabse dangerous part hai. product original object ka reference hai (copy nahi), to product.inStock = true seedha original data ko badal deta hai.

Loop ke baad:

js
{ id: 2, name: "Mouse", price: 500, inStock: true }  // pehle false tha!
Yaani Mouse ka inStock permanently true ho gaya. Ab bug sirf filter mein nahi hai, data corrupt ho chuka hai. Agar yeh array kahin aur use hoga (UI, cart, API), wahan bhi Mouse "in stock" dikhega. Is tarah ke bugs baad mein dhundhna bahut mushkil hota hai.
4. Fix
Minimal fix:

js
if (product.inStock === true) {
Ya simply (cleaner):

js
if (product.inStock) {
Better approach: filter use karo

js
function getAvailableProducts(products) {
    return products.filter((product) => product.inStock);
}
Yeh chhota hai, aur filter mein side effects ka chance kam hota hai kyunki yeh naya array return karta hai.

Output:

js
[
  { id: 1, name: "Laptop", price: 50000, inStock: true },
  { id: 3, name: "Keyboard", price: 1500, inStock: true }
]
5. Root cause kaise identify karoge?
console.log() se:

js
products.forEach((product) => {
    console.log("Before:", product.name, product.inStock);
    if (product.inStock = true) {
        console.log("Inside if:", product.name, product.inStock);
        availableProducts.push(product);
    }
});
Raj, excellent debugging! 🔥 Is baar tumne sirf visible bug nahi pakda, balki side effect aur data mutation bhi identify kiya.
Challenge 1 — Review
Task	Result
Bug identify karna	✅
= vs ===	✅
Assignment expression behavior	✅
Object reference samajhna	✅
Original data mutation identify karna	✅
Better implementation with filter()	✅
Ek important observation
Tumne likha:
filter() mein side effects ka chance kam hota hai.

Correct, lekin yaad rakhna: filter() automatically immutability guarantee nahi karta. Agar callback ke andar object mutate karoge, original object change ho sakta hai.

Example:
const result = products.filter(product => {
    product.inStock = true; // Original object mutate hoga!
    return product.inStock;
});
Isliye array methods use karte waqt bhi mutation ka dhyan rakhna.
Day 7 — Challenge 2 (Medium)
Async JavaScript + API Debugging
Ek developer users ki API se data fetch kar raha hai.
async function getUsers() {
    let users = [];

    fetch("https://jsonplaceholder.typicode.com/users")
        .then(response => response.json())
        .then(data => {
            users = data;
        });

    return users;
}

getUsers().then(users => {
    console.log("Users:", users);
});
Expected Output
API se 10 users milne chahiye.
Actual Output
Users: []
Tumhare tasks 🎯
1. users empty array kyu return ho raha hai?
2. fetch() asynchronous hai, iska yahan kya role hai?
3. Promise resolve hone se pehle return users execute kyu ho raha hai?
4. Is code ko fix karo.
5. async/await aur Promise chaining dono mein se kisi ek approach se solution likho.
Hint: fetch() ko call karne ke baad developer ne uske complete hone ka wait nahi kiya.

Pehle root cause explain karo, phir code fix likho. 💪
Yeh async bugs ka sabse common pattern hai: function async hai, lekin andar kuch bhi await nahi ho raha.
1. users empty array kyu return ho raha hai?
Execution ka order dekho:

js
let users = [];            // 1. users = []
fetch(...).then(...);      // 2. request shuru hui, lekin code ruka nahi
return users;              // 3. turant return, abhi bhi []
// ... kuch der baad response aaya, tab `users = data` chala
users = data tab chalta hai jab network response aa jaata hai (milliseconds baad). Tab tak getUsers() apni value return karke khatam ho chuka hota hai, aur caller ko wahi purana khaali array mil chuka hota hai.
2. fetch() asynchronous hai, iska role kya hai?
fetch() network request bhejta hai aur turant ek Promise return karta hai, response ka wait nahi karta. Asli kaam background mein hota hai, aur .then() ke callbacks baad mein event loop ke through chalte hain.

Dikkat yeh hai ki tumne us Promise ko na return kiya, na await kiya. Wo bas "hawa mein" chal raha hai aur function use ignore karke aage badh gaya.
3. Promise resolve hone se pehle return users kyu execute hota hai?
JavaScript single-threaded hai aur code upar se neeche synchronously chalta hai, jab tak tum explicitly na bolo ki "ruko". .then() sirf ek callback register karta hai ki "jab data aaye tab ye chalana". Wo function ko pause nahi karta. Isliye return users agli hi line pe chal jaata hai.

Aur kyunki function async hai, wo [] ko Promise mein wrap karke return karta hai. Isi liye getUsers().then(users => ...) mein tumhe [] mila.
4 & 5. Fix
Approach 1: async/await (recommended)

js
async function getUsers() {
    const response = await fetch("https://jsonplaceholder.typicode.com/users");
    const users = await response.json();
    return users;
}

getUsers().then(users => {
    console.log("Users:", users);
});
Yahan await function ko tab tak pause karta hai jab tak Promise resolve na ho jaye.

Approach 2: Promise chaining (bina async)

js
function getUsers() {
    return fetch("https://jsonplaceholder.typicode.com/users")
        .then(response => response.json());
}

getUsers().then(users => {
    console.log("Users:", users);
});
Yahan key cheez hai return fetch(...). Poori chain ka Promise return ho raha hai, to caller ka .then() tabhi chalega jab data aa jaye. Ab users variable ki zaroorat hi nahi.
Real-world mein error handling bhi add karo
fetch HTTP errors (404, 500) pe reject nahi karta, isliye response.ok check karna padta hai:

js
async function getUsers() {
    try {
        const response = await fetch("https://jsonplaceholder.typicode.com/users");
        if (!response.ok) {
            throw new Error(`HTTP error: ${response.status}`);
        }
        return await response.json();
    } catch (error) {
        console.error("Failed to fetch users:", error);
        return [];
    }
}
Root cause kaise pakdoge?
Timestamps ke saath logs lagao:

js
async function getUsers() {
    let users = [];
    console.log("1. fetch start");
    fetch(url).then(r => r.json()).then(data => {
        console.log("3. data aaya", data.length);
        users = data;
    });
    console.log("2. return users:", users);
    return users;
}
Raj! 🔥 Day 7 Challenge 2 ka analysis strong hai. Tumne asynchronous execution ka actual problem correctly identify kiya.
✅ Code Review
Concept	Result
Async execution order	✅
fetch() Promise behavior	✅
Missing await / return	✅
async/await solution	✅
Promise chaining solution	✅
HTTP error handling	✅
Debugging with timestamps	✅
Ek important concept
Tumne kaha:
await function ko pause karta hai.

Technically, await sirf current async function ke execution ko suspend karta hai, poore JavaScript application ko nahi.

Example:
async function test() {
    console.log("A");

    await new Promise(resolve => setTimeout(resolve, 2000));

    console.log("B");
}

test();
console.log("C");
Output:
A
C
B
JavaScript baaki synchronous code execute karta rehta hai.
Day 7 — Challenge 3 (Medium)
Express.js Middleware Debugging
Ab backend debugging karte hain. 🛠️

Ek Express application mein authentication middleware banaya gaya hai.
const express = require("express");

const app = express();

function authMiddleware(req, res, next) {
    const isLoggedIn = false;

    if (!isLoggedIn) {
        res.status(401).json({
            message: "Please login first"
        });
    }

    next();
}

app.get("/profile", authMiddleware, (req, res) => {
    res.json({
        name: "Raj",
        role: "Developer"
    });
});

app.listen(3000);
🐛 Problem
Jab user login nahi hota, expected response:
{
    "message": "Please login first"
}
Lekin actual behavior mein error aa raha hai:
Error [ERR_HTTP_HEADERS_SENT]:
Cannot set headers after they are sent to the client
Tumhare tasks
1. next() ka actual purpose kya hai?
2. Authentication fail hone ke baad bhi route handler kyu execute ho raha hai?
3. res.json() aur next() ke beech kya relationship hai?
4. Code fix karo.
5. Is type ka bug production authentication system mein kitna dangerous ho sakta hai?
Hint: Response send karne ke baad middleware ko execution continue karna chahiye ya stop?

Pehle apna analysis likho. 💪
Tumhare snippet mein upar ka part cut ho gaya hai (function signature aur isLoggedIn ki definition), to main maan raha hoon ki structure kuch aisa hai:

js
function authMiddleware(req, res, next) {
    const isLoggedIn = false; // ya koi token/session check
    // ... niche wala code
}
1. next() ka actual purpose kya hai?
next() Express ko bolta hai: "Mera kaam khatam, ab chain ke agle middleware ya route handler ko control do."

Agar tum next() call nahi karte aur response bhi nahi bhejte, to request atak jaati hai (hang). Agar next() call karte ho, to request aage badh jaati hai. Yaani next() ek gate kholne jaisa hai.
2. Auth fail hone ke baad bhi route handler kyu chal raha hai?
Dhyan se dekho:

js
if (!isLoggedIn) {
    res.status(401).json({ message: "Please login first" });
}   // <-- if yahan khatam, lekin function ruka nahi

next();  // <-- yeh har haal mein chalta hai
res.json() response bhejta hai, lekin function ko stop nahi karta. Control if block se bahar aata hai aur next() tak pahunch jaata hai. Isliye route handler bhi chal jaata hai.
3. res.json() aur next() ka relationship
Dono ka kaam alag hai, aur dono ko ek hi request mein saath nahi chalana chahiye:
	Kya karta hai
res.json()	Response client ko bhej deta hai, request ka cycle khatam
next()	Request ko aage kisi aur handler ko pass karta hai
Pehle res.json() ne response bhej diya. Phir next() ke through /profile handler ne dobara res.json({ name: "Raj", ... }) karne ki koshish ki. Ek request ka response sirf ek baar jaa sakta hai, isliye Express ne error diya:
ERR_HTTP_HEADERS_SENT: Cannot set headers after they are sent
Yeh error actually is baat ka signal hai ki tumhare code mein do baar response ja raha hai.
4. Fix
Tarika 1: return lagao (recommended)

js
function authMiddleware(req, res, next) {
    const isLoggedIn = false;

    if (!isLoggedIn) {
        return res.status(401).json({
            message: "Please login first"
        });
    }

    next();
}
Tarika 2: else use karo

js
if (!isLoggedIn) {
    res.status(401).json({ message: "Please login first" });
} else {
    next();
}
Dono kaam karte hain, lekin return res... pattern industry mein zyada common hai kyunki guard clause jaisa clean padhta hai aur else ka nesting nahi banta.
5. Production mein yeh kitna dangerous hai?
Yeh sirf crash ka issue nahi hai, security issue ban sakta hai.
- Protected code unauthenticated user ke liye bhi chal sakta hai. Is example mein sirf response duplicate hua, lekin agar handler database write kare, payment process kare, ya email bheje, to yeh sab action unauthorized user ke liye bhi execute ho jaayega, chahe client ko 401 mil gaya ho. User ko "denied" dikhega, lekin backend mein kaam ho chuka hoga.
- Crash / instability: Unhandled error se kuch setups mein process crash ho sakta hai ya requests hang ho sakti hain (DoS ka risk).
- Debug karna mushkil: Client ko sahi 401 dikhta hai, isliye bug testing mein chhup sakta hai, jabki server side pe side effects ho rahe hote hain.
Is liye rule yaad rakho:
Middleware mein response bhejne ke baad hamesha return karo, taaki aage ka code na chale.

Root cause kaise pakdoge?
js
function authMiddleware(req, res, next) {
    if (!isLoggedIn) {
        console.log("1. 401 bhej raha hoon");
        res.status(401).json({ message: "Please login first" });
    }
    console.log("2. next() call ho raha hai");
    next();
}

app.get("/profile", authMiddleware, (req, res) => {
    console.log("3. profile handler chala");
    ...
});
Raj, excellent debugging! 🔥 Tumne is baar ek important distinction samjha: response send karna aur function execution stop karna alag cheezein hain.
Day 7 — Challenge 3 Review
Concept	Result
next() ka purpose	✅
Middleware execution flow	✅
res.json() vs next()	✅
return res.json() fix	✅
Production security impact	✅
Debugging with logs	✅
Ek important clarification
Tumhara security analysis bilkul valid hai. Lekin ek distinction yaad rakhna:

ERR_HTTP_HEADERS_SENT ka matlab necessarily server crash nahi hota. Express error report karta hai; application ka actual behavior error handling aur runtime configuration par depend karta hai.

Aur tumhara recommended pattern:
function authMiddleware(req, res, next) {
    const isLoggedIn = false;

    if (!isLoggedIn) {
        return res.status(401).json({
            message: "Please login first"
        });
    }

    next();
}
Ye correct hai. ✅
Day 7 — Challenge 4 (Hard)
React + Node.js Integration Debugging
Ab frontend aur backend dono ko combine karte hain.

Scenario: React application Express backend se users fetch kar rahi hai.
Backend — Express.js
const express = require("express");

const app = express();

app.get("/api/users", (req, res) => {
    res.json([
        { id: 1, name: "Raj" },
        { id: 2, name: "Aman" }
    ]);
});

app.listen(5000, () => {
    console.log("Server running on port 5000");
});
Frontend — React
import { useEffect, useState } from "react";

function Users() {
    const [users, setUsers] = useState([]);

    useEffect(() => {
        async function fetchUsers() {
            const response = await fetch("/api/users");
            const data = await response.json();

            setUsers(data);
        }

        fetchUsers();
    }, []);

    return (
        <div>
            <h1>Users</h1>

            {users.map(user => (
                <p key={user.id}>{user.name}</p>
            ))}
        </div>
    );
}

export default Users;
🐛 Problem
Backend localhost:5000 par chal raha hai.

Frontend localhost:5173 par chal raha hai.

Lekin browser mein error aa raha hai:
GET http://localhost:5173/api/users 404 (Not Found)
Tumhare tasks 🎯
1. Request localhost:5173 par kyu ja rahi hai, 5000 par kyu nahi?
2. Frontend aur backend ke ports alag hone ka kya effect hai?
3. Is problem ko solve karne ke 2 methods kya hain?
4. Vite proxy kya hota hai?
5. Code fix karo.
Hint: fetch("/api/users") mein tumne backend ka port specify nahi kiya hai.

Pehle root cause identify karo. 💪
1. Request 5173 par kyu ja rahi hai, 5000 par kyu nahi?
js
fetch("/api/users")
Yeh ek relative URL hai (/ se shuru hota hai, domain nahi hai). Browser relative URL ko hamesha current page ke origin se jodta hai. Tumhara page http://localhost:5173 se load hua hai, to:
/api/users  →  http://localhost:5173/api/users
Browser ko pata hi nahi ki tumhara backend 5000 par hai. Wo wahi bhejta hai jahan se page aaya. Aur Vite dev server ke paas /api/users naam ka koi route nahi hai, isliye 404.
2. Ports alag hone ka effect
Browser ke liye origin = protocol + host + port. localhost:5173 aur localhost:5000 alag origins hain. Iske do effects hain:
- Routing: Relative URL sirf apne hi origin ko hit karta hai (jo tumhara 404 hai).
- CORS: Agar tum direct http://localhost:5000/api/users fetch karoge, to browser Same-Origin Policy ke wajah se response block kar dega, jab tak backend CORS headers (Access-Control-Allow-Origin) na bheje.
3. Solve karne ke 2 methods
Method 1: Full backend URL + CORS enable karo

Frontend:

jsx
const response = await fetch("http://localhost:5000/api/users");
Backend (Express):

js
import cors from "cors";
app.use(cors({ origin: "http://localhost:5173" }));
Method 2: Vite proxy (dev ke liye recommended)

Frontend code same rehta hai (fetch("/api/users")), bas Vite ko bata do ki /api wali requests 5000 par forward kare.
4. Vite proxy kya hota hai?
Vite dev server ek beech ka aadmi (middleman) ban jaata hai:
Browser → localhost:5173/api/users
              ↓ (Vite proxy forward karta hai)
          localhost:5000/api/users → response wapas browser ko
Browser ko lagta hai ki wo sirf 5173 se baat kar raha hai (same origin), to CORS ka issue hi nahi aata. Proxy server-to-server request karta hai, aur wahan Same-Origin Policy lagti hi nahi.

Note: Yeh sirf development mein kaam karta hai (Vite dev server chal raha ho tab). Production build mein proxy nahi hota.
5. Fix
vite.config.js:

js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
    plugins: [react()],
    server: {
        proxy: {
            "/api": {
                target: "http://localhost:5000",
                changeOrigin: true,
            },
        },
    },
});
Component: fetch("/api/users") waisa hi rehne do, koi change nahi.

Zaroori: vite.config.js badalne ke baad dev server restart karo (Ctrl+C, phir npm run dev). Config hot-reload se apply nahi hoti, aur log yahin atak jaate hain.

Agar backend ke routes /api prefix ke bina hain (jaise sirf /users), to rewrite lagao:

js
"/api": {
    target: "http://localhost:5000",
    changeOrigin: true,
    rewrite: (path) => path.replace(/^\/api/, ""),
},
Bonus: Better component (loading + error handling)
Abhi ek aur chhota issue hai: response.ok check nahi hai. Agar 404/500 aaya, to response.json() fail hoga ya galat data milega.

jsx
useEffect(() => {
    async function fetchUsers() {
        try {
            const response = await fetch("/api/users");
            if (!response.ok) {
                throw new Error(`HTTP error: ${response.status}`);
            }
            const data = await response.json();
            setUsers(data);
        } catch (error) {
            console.error("Failed to fetch users:", error);
        }
    }

    fetchUsers();
}, []);
Root cause kaise pakdoge?
1. Browser DevTools → Network tab kholo, failed request pe click karo. Request URL dekho: localhost:5173/api/users. Yahi proof hai ki request galat origin par gayi.
2. Browser address bar mein seedha http://localhost:5000/api/users kholo. Agar data aata hai, to backend theek hai aur problem sirf frontend ke URL mein hai.
Raj! 🔥 Ye tumhara ab tak ka strongest debugging analysis tha.

Tumne sirf 404 fix nahi kiya, balki Browser Origin, Same-Origin Policy, CORS aur Vite Proxy ka connection bhi explain kiya.
Day 7 — Challenge 4 Review
Concept	Result
Relative URL behavior	✅
Origin: protocol + host + port	✅
CORS explanation	✅
Full URL + CORS solution	✅
Vite Proxy	✅
Proxy configuration	✅
Dev server restart	✅
Network tab debugging	✅
Ek important clarification
Tumne likha:
Proxy server-to-server request karta hai, aur wahan Same-Origin Policy lagti hi nahi.

Conceptually correct. Browser ki Same-Origin Policy browser ke requests par apply hoti hai. Vite proxy backend tak request server-side forward karta hai, isliye browser ko cross-origin request nahi karni padti.
Day 7 — Challenge 5 (Hard)
Complete File Debugging — E-commerce Cart
Ab ek realistic debugging exercise karte hain.

Ek shopping cart application mein multiple bugs hain.

Tumhara task: Saare bugs identify karna, root cause explain karna aur code fix karna.
cart.js
const products = [
    { id: 1, name: "Laptop", price: 50000, stock: 5 },
    { id: 2, name: "Mouse", price: 500, stock: 10 },
    { id: 3, name: "Keyboard", price: 1500, stock: 0 }
];

let cart = [];

function addToCart(productId) {
    const product = products.find(p => p.id === productId);

    if (!product) {
        console.log("Product not found");
    }

    if (product.stock <= 0) {
        console.log("Out of stock");
    }

    const existingItem = cart.find(item => item.id === productId);

    if (existingItem) {
        existingItem.quantity++;
    } else {
        cart.push({
            ...product,
            quantity: 1
        });
    }

    product.stock--;
}

function calculateTotal() {
    let total = 0;

    cart.forEach(item => {
        total = item.price + item.quantity;
    });

    return total;
}

function getCartItems() {
    return cart.map(item => {
        item.totalPrice = item.price * item.quantity;
    });
}
Expected Behavior
1. Invalid product ID par error message aaye aur function stop ho.
2. Out-of-stock product cart mein add na ho.
3. Existing product add karne par quantity increase ho.
4. Stock negative na ho.
5. Cart total correctly calculate ho.
6. Cart items ke saath individual totalPrice return ho.
Tumhare tasks 🎯
Part A — Bug Hunting

Saare bugs identify karo. Minimum 5 bugs hone chahiye.

Part B — Root Cause

Har bug ka reason explain karo.

Part C — Fix

Complete corrected code likho.

Part D — Dry Run

Ye operations perform karke final cart aur stock values batao:
addToCart(1);
addToCart(1);
addToCart(2);
addToCart(3);
addToCart(999);

console.log(calculateTotal());
console.log(getCartItems());
💡 Important: Is baar main hints tabhi dunga jab tum maangoge. Pehle independently investigate karo.

Ye Day 7 ka final challenge hai.
Part A & B: Bugs aur Root Cause
Bug 1: Invalid product par function stop nahi hota (addToCart)

js
if (!product) {
    console.log("Product not found");
}   // return nahi hai
Sirf log hota hai, function aage chalta rehta hai. Phir agli line product.stock pe product undefined hai, to TypeError: Cannot read properties of undefined crash. Yeh wahi "response ke baad stop nahi hua" wala pattern hai jo middleware mein dekha tha.

Bug 2: Out-of-stock product phir bhi cart mein add ho jaata hai

js
if (product.stock <= 0) {
    console.log("Out of stock");
}   // yahan bhi return nahi hai
Message print hota hai, lekin code aage badhkar Keyboard ko cart mein push kar deta hai.

Bug 3: Stock negative ho sakta hai

product.stock-- har haal mein chalta hai. Bug 2 ki wajah se Keyboard ka stock 0 se -1 ho jaata hai. Root cause wahi hai: guard clauses mein return nahi hai.

Bug 4: calculateTotal mein + aur = galat hain

js
total = item.price + item.quantity;
Do galtiyan ek line mein:
- = ki jagah += chahiye. Warna har iteration pichla total overwrite karta hai, sirf last item ka value bachta hai.
- price + quantity nahi, price * quantity chahiye (price aur quantity ko add karna logically meaningless hai).
Bug 5: getCartItems mein map kuch return nahi karta

js
return cart.map(item => {
    item.totalPrice = item.price * item.quantity;
});   // arrow function ke {} body mein return nahi hai
{ } wali arrow function implicitly return nahi karti. Result: [undefined, undefined, ...].

Bug 6: map ke andar original object mutate ho raha hai

item.totalPrice = ... cart ke original objects mein totalPrice property permanently daal deta hai. map se naya array banta hai, lekin objects wahi purane hain. Baad mein quantity badalne par totalPrice stale ho sakta hai. Fix: naya object return karo.

Bonus: Stock aur quantity ka relation

Cart mein quantity stock se zyada nahi honi chahiye. Hamare fix mein stock <= 0 check ye cover kar leta hai, kyunki har add ke baad stock ghat'ta hai.
Part C: Corrected Code
js
const products = [
    { id: 1, name: "Laptop", price: 50000, stock: 5 },
    { id: 2, name: "Mouse", price: 500, stock: 10 },
    { id: 3, name: "Keyboard", price: 1500, stock: 0 }
];

let cart = [];

function addToCart(productId) {
    const product = products.find(p => p.id === productId);

    if (!product) {
        console.log("Product not found");
        return;
    }

    if (product.stock <= 0) {
        console.log("Out of stock");
        return;
    }

    const existingItem = cart.find(item => item.id === productId);

    if (existingItem) {
        existingItem.quantity++;
    } else {
        cart.push({ ...product, quantity: 1 });
    }

    product.stock--;
}

function calculateTotal() {
    let total = 0;

    cart.forEach(item => {
        total += item.price * item.quantity;
    });

    return total;
}

function getCartItems() {
    return cart.map(item => ({
        ...item,
        totalPrice: item.price * item.quantity
    }));
}
Same cheez reduce se bhi likh sakte ho:

js
const calculateTotal = () =>
    cart.reduce((sum, item) => sum + item.price * item.quantity, 0);
Ek design note: cart.push({ ...product, quantity: 1 }) mein cart item product ki copy hai, isliye cart ke andar ka stock field purana snapshot ban jaata hai. Real app mein cart mein sirf id aur quantity rakhna better hota hai, baaki info products se lookup karo.
Part D: Dry Run
Starting state: Laptop stock 5, Mouse stock 10, Keyboard stock 0, cart khaali.
Call	Kya hota hai	Cart	Stock
addToCart(1)	Laptop naya, quantity 1	Laptop x1	Laptop 4
addToCart(1)	Laptop exists, quantity++	Laptop x2	Laptop 3
addToCart(2)	Mouse naya	Laptop x2, Mouse x1	Mouse 9
addToCart(3)	Prints Out of stock, return	Koi change nahi	Keyboard 0
addToCart(999)	Prints Product not found, return	Koi chan	
Raj, tumhara debugging analysis kaafi solid hai. 👏 Tumne original code ke saare major bugs identify kiye hain, aur corrected code bhi logically sahi hai.

Kuch important observations:
✅ Tumhari understanding bilkul sahi hai
- Guard clauses: Invalid product aur out-of-stock product ke baad return lagana zaroori hai.
- Stock management: Stock decrement sirf successful cart addition ke baad hona chahiye.
- Accumulator: total += item.price * item.quantity correct calculation hai.
- Map: Object return karne ke liye ({ ... }) use karna sahi hai.
- Immutability: Spread operator se naya object banana original cart item ko mutate hone se bachata hai.
- Reduce: Tumhara reduce() implementation bhi correct hai.
🔍 Ek chhoti clarification
Tumne likha:
stock <= 0 check quantity ko stock se zyada hone se rokta hai.

Ye correct hai, kyunki har successful addition par stock decrement ho raha hai aur quantity increment. Lekin ye tabhi reliable hai jab stock ko update karne ka doosra koi independent mechanism na ho.
Dry Run ka final result
Tumhare corrected code ke according:

calculateTotal()
100500
getCartItems()
[
  {
    id: 1,
    name: "Laptop",
    price: 50000,
    stock: 5,
    quantity: 2,
    totalPrice: 100000
  },
  {
    id: 2,
    name: "Mouse",
    price: 500,
    stock: 10,
    quantity: 1,
    totalPrice: 500
  }
]
Keyboard add nahi hoga aur invalid ID par function immediately stop hoga.

Day 7 complete! 🎯

Ek important debugging habit tumne demonstrate ki: sirf error fix nahi karna, balki data mutation, control flow aur business logic ke impact ko bhi samajhna.