🚀 Day 20 – Debugging Practice
Today's focus: Advanced API Integration & Backend Logic
Today's challenges
Challenge	Topic	Level
1	React State & API Synchronization	Medium
2	useEffect & Race Conditions	Hard
3	TypeScript API Response Bugs	Medium
4	Node.js Async Operations	Hard
5	Database & Backend Logic Debugging	Hard
Rules:
- Main buggy code aur questions dunga.
- Tum pehle khud debug karoge.
- Stuck hone par hints milenge.
- Solution tabhi milega jab zaroorat hogi.
- Har challenge ke baad code review aur score milega.
Challenge 1 – React State & API Synchronization
Level: Medium
Scenario
Tum ek user dashboard bana rahe ho. API se users fetch hote hain aur search input ke according filter hote hain.

Developer ne ye code likha:
import { useEffect, useState } from "react";

interface User {
  id: number;
  name: string;
}

function UserDashboard() {
  const [users, setUsers] = useState<User[]>([]);
  const [search, setSearch] = useState("");

  const [filteredUsers, setFilteredUsers] = useState<User[]>([]);

  useEffect(() => {
    fetch("/api/users")
      .then(res => res.json())
      .then(data => {
        setUsers(data);
        setFilteredUsers(users);
      });
  }, []);

  useEffect(() => {
    const filtered = users.filter(user =>
      user.name.toLowerCase().includes(search.toLowerCase())
    );

    setFilteredUsers(filtered);
  }, [search]);

  return (
    <div>
      <input
        value={search}
        onChange={e => setSearch(e.target.value)}
        placeholder="Search users..."
      />

      {filteredUsers.map(user => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}

export default UserDashboard;
🧠 Your Tasks
Q1. API se users successfully fetch hone ke baad bhi filteredUsers empty kyun reh sakta hai?

Q2. setUsers(data) ke immediately baad users ki value kya hogi?

Q3. Second useEffect mein dependency array [search] hai. Kya ye sufficient hai?

Q4. Agar user search input mein raj type karta hai, toh filtering kaise work karegi?

Q5. Kya filteredUsers ko separate state mein rakhna necessary hai? Kya koi better approach hai?

Bonus: Is component ko debug karke improve karo.

💡 Important: Abhi code mat change karna. Pehle Q1–Q5 ka reasoning explain karo. Main tumhare answers review karunga.

Q1. filteredUsers empty kyun reh sakta hai?
Problem in lines mein hai:

ts
setUsers(data);
setFilteredUsers(users); // users abhi bhi [] hai
Ye effect first render par bana tha, isliye iske closure mein users ki value [] hai (stale closure). Doosra useEffect sirf search change hone par chalta hai, to data aane par dobara filter nahi hota. List tab tak empty rahegi jab tak aap input mein kuch type na karo.
Q2. setUsers(data) ke turant baad users kya hoga?
Wahi purani value, yahan []. setUsers variable ko turant change nahi karta, wo re-render schedule karta hai. Nayi value agle render mein milti hai.
Q3. Kya [search] sufficient hai?
Nahi. Effect users aur search dono use karta hai, isliye [users, search] hona chahiye. Isse bug fix ho jayega, lekin Q5 wala tareeka better hai.
Q4. raj type karne par kya hoga?
onChange har keystroke par chalega: r → ra → raj. Har baar search update hoga, component re-render hoga aur effect filter karega.

Matching case-insensitive aur substring wali hai, to Raj Patel, RAJESH aur Dhiraj teeno match honge. Effect ke baad setFilteredUsers ek extra render bhi karata hai.
Q5. Kya alag state zaroori hai?
Nahi. filteredUsers ko users aur search se calculate kiya ja sakta hai, yaani ye derived data hai. Ise render ke time nikalo, to sync ka bug hi khatam.
Bonus: Improved code
tsx
import { useEffect, useState } from "react";

interface User {
  id: number;
  name: string;
}

function UserDashboard() {
  const [users, setUsers] = useState<User[]>([]);
  const [search, setSearch] = useState("");
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function loadUsers() {
      try {
        const res = await fetch("/api/users", { signal: controller.signal });
        if (!res.ok) throw new Error(`Request failed: ${res.status}`);
        const data: User[] = await res.json();
        setUsers(data);
      } catch (err) {
        if (controller.signal.aborted) return;
        setError(err instanceof Error ? err.message : "Something went wrong");
      }
      if (!controller.signal.aborted) setLoading(false);
    }

    loadUsers();
    return () => controller.abort();
  }, []);

  const query = search.trim().toLowerCase();
  const filteredUsers = users.filter(user =>
    user.name.toLowerCase().includes(query)
  );

  if (loading) return <p>Loading...</p>;
  if (error) return <p role="alert">{error}</p>;

  return (
    <div>
      <input
        aria-label="Search users"
        value={search}
        onChange={e => setSearch(e.target.value)}
        placeholder="Search users..."
      />

      {filteredUsers.length === 0 ? (
        <p>No users found</p>
      ) : (
        filteredUsers.map(user => <p key={user.id}>{user.name}</p>)
      )}
    </div>
  );
}

export default UserDashboard;
Raj! 🔥 This is a very strong attempt. Tumne sirf bugs identify nahi kiye, balki component ka data flow bhi understand kiya.

Especially Q5 ka answer bilkul sahi direction mein hai.
📝 Challenge 1 – Code Review
Question	Score	Feedback
Q1	2/2	Correct
Q2	2/2	Correct
Q3	2/2	Correct
Q4	2/2	Correct
Q5	2/2	Correct
Bonus	9.5/10	Excellent
Total: 19.5/20 🏆
🔍 Important concepts from your solution
1. Stale Closure
Tumne correctly identify kiya ki first render ke effect mein users ki initial value [] capture hui thi.

Ek important distinction:
- setUsers(data) state update schedule karta hai.
- Existing render ke closure mein users automatically update nahi hota.
- Next render mein updated state available hoti hai.
2. Derived State
Tumhara approach:
const filteredUsers = users.filter(user =>
  user.name.toLowerCase().includes(query)
);
Ye original implementation se better hai.

Why?

Pehle:
- users state
- filteredUsers state
- Synchronization ke liye extra useEffect
- Extra render
Ab:
- Sirf users aur search state.
- Filtering automatically calculate hoti hai.
- Synchronization bug nahi.
3. AbortController
Tumne bonus mein AbortController bhi implement kiya.
const controller = new AbortController();

fetch("/api/users", {
  signal: controller.signal
});
Aur cleanup:
return () => controller.abort();
Isse component unmount hone par pending request abort ho sakti hai.
⚠️ One small improvement
Tumhara setLoading(false) catch block ke baad hai. Code currently work karta hai, lekin production code mein finally use karna cleaner rahega.

Example:
try {
  // API request
} catch (err) {
  // Error handling
} finally {
  if (!controller.signal.aborted) {
    setLoading(false);
  }
}
Also, const data: User[] = await res.json() TypeScript ko runtime validation nahi deta. API response ko actual runtime par validate karna alag step hai.
🚀 Day 20 – Challenge 2
Topic: useEffect & Race Conditions
Difficulty: Hard

Ab ek real-world debugging scenario.

Tumhare paas ek search component hai jo API se products fetch karta hai.
import { useEffect, useState } from "react";

interface Product {
  id: number;
  name: string;
}

function ProductSearch() {
  const [search, setSearch] = useState("");
  const [products, setProducts] = useState<Product[]>([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    async function searchProducts() {
      setLoading(true);

      const response = await fetch(
        `/api/products?search=${search}`
      );

      const data = await response.json();

      setProducts(data);
      setLoading(false);
    }

    if (search) {
      searchProducts();
    }
  }, [search]);

  return (
    <div>
      <input
        value={search}
        onChange={e => setSearch(e.target.value)}
        placeholder="Search products..."
      />

      {loading && <p>Loading...</p>}

      {products.map(product => (
        <p key={product.id}>{product.name}</p>
      ))}
    </div>
  );
}

export default ProductSearch;
🧠 Your Tasks
Q1. User quickly laptop type karta hai. Multiple API requests fire ho sakti hain?

Q2. Suppose:
- Request A: lap
- Request B: laptop
Request B pehle complete ho jaati hai, lekin Request A baad mein complete hoti hai.

UI mein kya problem aa sakti hai?

Q3. Is problem ko Race Condition kyun kehte hain?

Q4. Agar component unmount ho jaaye aur API request pending ho, toh kya issue ho sakta hai?

Q5. AbortController aur cleanup function is problem ko kaise solve karte hain?

Bonus: Component ko improve karo using:
- AbortController
- Proper error handling
- Loading management
- HTTP status checking
Abhi pehle Q1–Q5 attempt karo. Full code baad mein likhna. 😎

Q1. Kya multiple API requests fire hongi?
Haan. Har keystroke par search badalta hai aur effect chalta hai, to laptop ke liye 6 requests jayengi: l, la, lap, lapt, lapto, laptop.
Q2. lap ka response baad mein aaye to?
Input mein laptop likha hoga, lekin list mein lap ke results dikhenge, kyunki aakhri setProducts purane response ne kiya. Saath hi, laptop ka response aate hi loading band ho jayega, jabki lap abhi pending hai.
Q3. Ise Race Condition kyun kehte hain?
Kyunki requests ke beech "race" hai aur final result is par depend karta hai ki kaun pehle complete hua, na ki kaun pehle bheja gaya. Network ka order guaranteed nahi hota.
Q4. Unmount ke time request pending ho to?
Request chalti rehti hai, bandwidth waste hoti hai, aur response aane par code setState call karta hai. React 18 se pehle iska warning aata tha. React 18+ mein ye chupchaap ignore hota hai, lekin request phir bhi cancel nahi hoti.
Q5. AbortController aur cleanup kaise help karte hain?
React cleanup ko agla effect chalne se pehle aur unmount par call karta hai. Usme controller.abort() karne se purani request cancel ho jaati hai. Uska fetch (ya res.json()) AbortError se reject hota hai, to purana data UI mein nahi aata.
Bonus: Improved code
tsx
import { useEffect, useState } from "react";

interface Product {
  id: number;
  name: string;
}

function ProductSearch() {
  const [search, setSearch] = useState("");
  const [products, setProducts] = useState<Product[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const query = search.trim();

  useEffect(() => {
    setProducts([]);
    setError(null);
    setLoading(Boolean(query));
    if (!query) return;

    const controller = new AbortController();

    async function searchProducts() {
      try {
        const res = await fetch(
          `/api/products?search=${encodeURIComponent(query)}`,
          { signal: controller.signal }
        );
        if (!res.ok) throw new Error(`Request failed: ${res.status}`);
        const data: Product[] = await res.json();
        setProducts(data);
      } catch (err) {
        if (controller.signal.aborted) return;
        setError(err instanceof Error ? err.message : "Something went wrong");
      }
      if (!controller.signal.aborted) setLoading(false);
    }

    const timer = setTimeout(searchProducts, 300); // debounce

    return () => {
      clearTimeout(timer);
      controller.abort();
    };
  }, [query]);

  return (
    <div>
      <input
        aria-label="Search products"
        value={search}
        onChange={e => setSearch(e.target.value)}
        placeholder="Search products..."
      />

      {loading && <p>Loading...</p>}
      {error && <p role="alert">{error}</p>}
      {query && !loading && !error && products.length === 0 && (
        <p>No products found</p>
      )}
      {products.map(product => (
        <p key={product.id}>{product.name}</p>
      ))}
    </div>
  );
}

export default ProductSearch;
Raj! 🔥 Challenge 2 mein tumne kaafi achha perform kiya. Especially tumne race condition ko sirf definition se nahi, actual request execution order se explain kiya.

Tumhara bonus code bhi strong hai. Ek interesting cheez: tumne Debouncing bhi implement kar diya, jo original challenge mein explicitly required nahi tha. 👏
📝 Challenge 2 – Code Review
Question	Score	Feedback
Q1	2/2	Correct
Q2	2/2	Correct
Q3	2/2	Correct
Q4	2/2	Correct
Q5	2/2	Correct
Bonus	9/10	Excellent
Total: 19/20
🔍 Senior Developer Review
1. Race Condition – Perfect understanding
Tumne correctly explain kiya:
- Request A starts first.
- Request B starts second.
- Request B finishes first.
- Request A finishes later.
- Old response overwrites new response.
Yahi race condition hai.
2. AbortController – Correct implementation
Tumhara cleanup:
return () => {
  clearTimeout(timer);
  controller.abort();
};
Ismein do important operations hain:
- clearTimeout() → pending debounce timer cancel.
- abort() → ongoing fetch request cancel.
Good implementation!
3. Debouncing – Extra concept unlocked 🎯
Tumne ye implement kiya:
const timer = setTimeout(searchProducts, 300);
Iska matlab user typing stop karne ke 300ms baad API request jayegi.

Example:
User types: laptop

l       → timer starts
la      → previous timer cancelled
lap     → previous timer cancelled
lapt    → previous timer cancelled
lapto   → previous timer cancelled
laptop  → timer starts

300ms later → API request
Isse unnecessary API requests reduce hoti hain.
4. One improvement in your code
Tumne setLoading(false) ko catch ke baad likha hai.

Better approach:
try {
  // API request
} catch (err) {
  // Error handling
} finally {
  if (!controller.signal.aborted) {
    setLoading(false);
  }
}
finally success aur failure dono situations mein execute hota hai.

Ek additional observation: setLoading(true) aur setProducts([]) effect ke andar hain. React mein ye state updates extra renders create kar sakte hain. Larger applications mein loading state aur previous results preserve karne ki strategy bhi consider karna.
🚀 Day 20 – Challenge 3
Topic: TypeScript API Response Bugs
Difficulty: Medium–Hard

Ab frontend TypeScript debugging karenge.
Scenario
Tum ek dashboard bana rahe ho jo backend se user information fetch karta hai.

Developer ne ye code likha:
import { useEffect, useState } from "react";

interface User {
  id: number;
  name: string;
  email: string;
}

function UserDashboard() {
  const [users, setUsers] = useState<User[]>([]);

  useEffect(() => {
    async function fetchUsers() {
      const response = await fetch("/api/users");

      const data: User[] = await response.json();

      setUsers(data);
    }

    fetchUsers();
  }, []);

  return (
    <div>
      {users.map(user => (
        <div key={user.id}>
          <h3>{user.name.toUpperCase()}</h3>
          <p>{user.email.toLowerCase()}</p>
        </div>
      ))}
    </div>
  );
}

export default UserDashboard;
🧠 Your Tasks
Q1. Kya const data: User[] likhne se guarantee milti hai ki API se actual mein User[] hi aayega?

Q2. Agar backend ye response bhejta hai:
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Raj",
      "email": "raj@gmail.com"
    }
  ]
}
Toh current code mein kya problem hogi?

Q3. Agar kisi user ka name null ya undefined ho, toh toUpperCase() kya karega?

Q4. TypeScript compile-time checking aur runtime validation mein kya difference hai?

Q5. API response ko safely validate karne ke liye Zod jaisi library ka kya role hai?
Bonus Challenge
Is component ko improve karo:
- API response validation.
- HTTP status checking.
- Proper error handling.
- Loading state.
- Safe rendering.
Pehle Q1–Q5 attempt karo. Is challenge mein TypeScript ke ek important real-world concept ko master karenge: Never blindly trust API data. 💻

Q1. Kya data: User[] guarantee deta hai?
Nahi. response.json() ka type any hota hai, to TypeScript aapki baat maan leta hai. Compile hone ke baad saare types hat jaate hain, aur runtime par kuch bhi check nahi hota.
Q2. Wrapped response aaye to?
data ek object hoga, array nahi. setUsers(data) chal jayega, lekin agle render par TypeError: users.map is not a function aayega aur component crash ho jayega. Sahi value data.data hai.
Q3. name null ya undefined ho to?
user.name.toUpperCase() TypeError throw karega. Error Boundary na ho to sirf wo user nahi, poora React tree unmount ho jaata hai aur blank screen dikhti hai.
Q4. Compile-time vs runtime
	TypeScript check	Runtime validation
Kab	Code build/likhte waqt	Code chalte waqt
Kya check karta hai	Aapka code types follow karta hai ya nahi	Actual data sahi shape mein hai ya nahi
API data	Verify nahi kar sakta	Verify kar sakta hai
Q5. Zod ka role
Zod mein aap ek schema likhte ho jo runtime par data check karta hai. Usi schema se TypeScript type bhi ban jaata hai (z.infer), to type do jagah nahi likhna padta.
Bonus: Improved code
tsx
import { useEffect, useState } from "react";
import { z } from "zod";

const UserSchema = z.object({
  id: z.number(),
  name: z.string().nullish(),
  email: z.string().nullish(),
});

const ResponseSchema = z.object({
  success: z.literal(true),
  data: z.array(UserSchema),
});

type User = z.infer<typeof UserSchema>;

function UserDashboard() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchUsers() {
      try {
        const res = await fetch("/api/users", { signal: controller.signal });
        if (!res.ok) throw new Error(`Request failed: ${res.status}`);

        const result = ResponseSchema.safeParse(await res.json());
        if (!result.success) {
          console.error(result.error.issues);
          throw new Error("Invalid data from server");
        }

        setUsers(result.data.data);
      } catch (err) {
        if (controller.signal.aborted) return;
        setError(err instanceof Error ? err.message : "Something went wrong");
      }
      if (!controller.signal.aborted) setLoading(false);
    }

    fetchUsers();
    return () => controller.abort();
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p role="alert">{error}</p>;
  if (users.length === 0) return <p>No users found</p>;

  return (
    <div>
      {users.map(user => (
        <div key={user.id}>
          <h3>{user.name?.toUpperCase() ?? "UNKNOWN"}</h3>
          <p>{user.email?.toLowerCase() ?? "No email"}</p>
        </div>
      ))}
    </div>
  );
}

export default UserDashboard;
Raj! 🔥 This is one of your strongest TypeScript debugging attempts so far.

Tumne TypeScript ke compile-time aur runtime differences correctly explain kiye. Bonus mein Zod integrate karna bhi excellent decision tha.
📝 Challenge 3 – Code Review
Question	Score	Feedback
Q1	2/2	Correct
Q2	2/2	Correct
Q3	2/2	Correct
Q4	2/2	Correct
Q5	2/2	Correct
Bonus	9.5/10	Excellent
Total: 19.5/20 🏆
🔍 Senior Developer Review
1. TypeScript + API response
Tumhara explanation correct hai.
const data: User[] = await response.json();
TypeScript actual API response verify nahi karta.

Ek important detail: response.json() ka standard TypeScript return type Promise<any> hota hai. Isliye explicit annotation actual runtime safety provide nahi karti.
2. Zod implementation
Tumhara schema:
const UserSchema = z.object({
  id: z.number(),
  name: z.string().nullish(),
  email: z.string().nullish(),
});
Aur:
type User = z.infer<typeof UserSchema>;
Excellent! Ab schema aur TypeScript type ek hi source se generate ho rahe hain.

New concept:
- nullable() → null accept karta hai.
- optional() → undefined accept karta hai.
- nullish() → Dono accept karta hai.
Example:
name: z.string().nullish()
Valid:
- "Raj"
- null
- undefined
3. One important production improvement
Tumne:
const result = ResponseSchema.safeParse(await res.json());
Correctly implement kiya.

Lekin ek subtle point:

Zod ka z.object() by default unknown object properties strip karta hai. Agar backend extra properties bhejta hai, toh woh automatically remove ho sakti hain.

Agar strict response structure chahiye, toh Zod version ke according .strict() ya z.strictObject() consider kar sakte ho.
4. Error handling
Tumhara AbortController aur error handling bhi correct hai.

Ek small improvement: setLoading(false) ko finally mein rakhna cleaner rahega.
📊 Day 20 Progress
Challenge	Topic	Score
1	React State & API Synchronization	19.5/20
2	useEffect & Race Conditions	19/20
3	TypeScript API Response Bugs	19.5/20
	Total	58/60
Current score: 96.67% 🥇
🚀 Day 20 – Challenge 4
Topic: Node.js Async Operations & Promise Handling
Difficulty: Hard

Ab backend par chalte hain.
Scenario
Tum ek Node.js API bana rahe ho jo multiple users ke orders process karti hai.

Developer ne ye code likha:
const express = require("express");
const app = express();

app.use(express.json());

app.post("/process-orders", async (req, res) => {
  const orders = req.body.orders;

  const results = orders.map(async (order) => {
    const result = await processOrder(order);
    return result;
  });

  res.status(200).json({
    success: true,
    results
  });
});

app.listen(5000);
🧠 Your Tasks
Q1. map() ke andar async callback use karne par results mein actual values hongi ya Promises?

Q2. API response bhejte waqt kya saare orders process ho chuke honge?

Q3. Promise.all() is problem ko kaise solve karega?

Q4. Agar ek order process karte waqt error aaye, toh Promise.all() ka behaviour kya hoga?

Q5. Promise.all() aur Promise.allSettled() mein kya difference hai?
Bonus Challenge 💻
Is API ko improve karo:
- Promise.all() use karo.
- Proper error handling.
- Empty orders validation.
- Invalid request handling.
- Correct HTTP responses.
Pehle Q1–Q5 attempt karo.

Aaj ka important concept: Async code likhna aur async code ko properly wait karwana, dono alag skills hain. 😎

Q1. results mein values hongi ya Promises?
Promises. async function hamesha Promise return karta hai, aur map() uska wait nahi karta. Isliye results ban jata hai [Promise, Promise, Promise].

JSON mein Promise empty object ban jata hai, to client ko ye milega:

json
{ "success": true, "results": [{}, {}, {}] }
Q2. Response ke waqt saare orders process ho chuke honge?
Guarantee nahi. map() saare processOrder() calls start kar deta hai, aur res.json() turant chal jata hai. Agar processing async hai (DB, payment API), to response pehle chala jayega, phir bhi usmein success: true likha hoga.
Q3. Promise.all() kaise solve karega?
Wo saare Promises ke fulfill hone ka wait karta hai aur values ka array deta hai, input ke order mein:

js
const results = await Promise.all(
  orders.map((order) => processOrder(order))
);
Orders ek saath (concurrently) chalte hain, ek ke baad ek nahi.
Q4. Ek order mein error aaye to?
Promise.all() pehle rejection par hi reject ho jata hai, aur successful results aapko nahi milte.

Lekin baaki orders cancel nahi hote. Wo background mein chalte rehte hain, to ho sakta hai kuch orders save ya charge ho jayein aur client ko sirf error dikhe. Retry karne par duplicate orders ban sakte hain.

try/catch bhi zaroori hai. Express 4 mein iske bina request latak sakti hai aur naye Node versions mein server crash ho sakta hai.
Q5. Promise.all() vs Promise.allSettled()
	Promise.all()	Promise.allSettled()
Ek fail ho to	Turant reject	Sabke khatam hone ka wait
Result	Values ka array	{status, value} ya {status, reason}
Kab use karein	Jab sabka success zaroori ho	Jab partial success chalega
Orders ke case mein allSettled() aksar better hota hai, kyunki client ko pata chalta hai ki kaunsa order pass hua aur kaunsa fail.
Bonus ab aap try karo 💻 Code bhejo, main review karunga. Hint: req.body?.orders par Array.isArray() aur length check karo, galat input par 400 do, aur unexpected error par 500.
Raj! 🔥 Q1–Q5 mein excellent performance. Especially Q4 mein tumne ek important production-level problem identify ki: Promise rejection hone ke baad bhi baaki operations continue karte hain.

Ye understanding real-world backend development mein bahut important hai.
📝 Challenge 4 – Theory Review
Question	Score	Feedback
Q1	2/2	Correct
Q2	2/2	Correct
Q3	2/2	Correct
Q4	2/2	Correct
Q5	2/2	Correct
Total	10/10	🏆
Ek important production-level observation
Tumne Promise.allSettled() ko orders ke liye better bataya.

Ye situation par depend karta hai:
- Independent orders hain aur partial success allowed hai → Promise.allSettled().
- Saare orders ek atomic business transaction ka part hain → Database transaction better ho sakta hai.
- Payment processing hai → Idempotency keys aur duplicate-charge protection important hain.
Promise.all() fail hone par baaki promises automatically cancel nahi karta.
💻 Bonus Challenge – Your Turn
Ab tumhe API implement karni hai.
Requirements
1. req.body?.orders validate karo.
2. Orders array empty nahi honi chahiye.
3. Invalid request par 400 Bad Request.
4. Saare orders process hone ka wait karo.
5. Successful processing par 200.
6. Unexpected error par 500.
7. Proper try/catch use karo.
Starter Code
const express = require("express");
const app = express();

app.use(express.json());

app.post("/process-orders", async (req, res) => {
  // Your implementation here
});

app.listen(5000);
Important: Is challenge mein Promise.all() use karna hai, Promise.allSettled() nahi.

Apna complete code bhejo. Main senior developer ki tarah review karunga. 😎

const express = require("express");
const app = express();

app.use(express.json());

// Demo function, yahan apna real DB/payment logic lagana
async function processOrder(order) {
  return { ...order, status: "processed" };
}

app.post("/process-orders", async (req, res) => {
  try {
    const orders = req.body?.orders;

    if (!Array.isArray(orders) || orders.length === 0) {
      return res.status(400).json({
        success: false,
        message: "orders must be a non-empty array",
      });
    }

    const results = await Promise.all(
      orders.map((order) => processOrder(order))
    );

    return res.status(200).json({ success: true, results });
  } catch (error) {
    console.error("Order processing failed:", error);

    return res.status(500).json({
      success: false,
      message: "Internal server error",
    });
  }
});

// Galat JSON route tak pahunchta hi nahi, isliye alag handler
app.use((err, req, res, next) => {
  const status = err.status || 500;

  res.status(status).json({
    success: false,
    message: status < 500 ? "Invalid request body" : "Internal server error",
  });
});

app.listen(5000);
Important points:
- Array.isArray() check missing body, string ya object, sabko pakad leta hai.
- return lagane se validation fail hone par aage ka code nahi chalta.
- Error ki details sirf server log mein jati hain, client ko nahi.
- 500 aane par bhi kuch orders process ho chuke ho sakte hain. Real app mein transaction ya idempotency key use karo, taaki retry par duplicate order na bane.
Test cases:
Body	Expected
"{""orders"":[{""id"":1}]}"	200
"{""orders"":[]}"	400
"{""orders"":""abc""}"	400
{}	400
"{""orders"":[ (tuta JSON)"	
Raj! 🔥 This is a very good backend implementation. Tumne sirf requirements complete nahi ki, balki malformed JSON handling aur production-level duplicate processing risks bhi consider kiye.
📝 Senior Developer Code Review
Requirement	Result
Request validation	✅ Correct
Empty array validation	✅ Correct
Promise.all()	✅ Correct
try/catch	✅ Correct
HTTP 200 response	✅ Correct
HTTP 400 response	✅ Correct
Generic HTTP 500 response	✅ Correct
Malformed JSON handling	✅ Correct
Score: 19.5/20 🏆
🔍 3 Important Observations
1. Malformed JSON handling – Excellent
Tumne route ke baad error middleware add kiya:
app.use((err, req, res, next) => {
  const status = err.status || 500;

  res.status(status).json({
    success: false,
    message: status < 500
      ? "Invalid request body"
      : "Internal server error",
  });
});
Ye important hai because express.json() middleware malformed JSON ko route execute hone se pehle reject kar sakta hai.

Tumhara test case:
{"orders":[
Expected response: 400 Bad Request.

Correct! ✅
2. One production improvement
Tumhara current validation check karta hai ki orders array hai aur empty nahi hai.

Lekin ye check nahi karta ki array ke andar valid orders hain.

Example:
{
  "orders": [null, 123, "hello", {}]
}
Ye current validation pass kar jayega.

Production mein individual order validation bhi add karni hogi.
3. Promise.all limitation
Tumne correctly identify kiya:

Agar 5 orders mein se 3 successfully process ho gaye aur 4th fail ho gaya, toh Promise.all() reject ho jayega.

Lekin pehle 3 operations automatically rollback nahi honge.

Real-world solution:
- Database transactions
- Idempotency keys
- Retry strategy
- Proper payment-state management
📊 Day 20 Progress
Challenge	Topic	Score
1	React State & API Synchronization	19.5/20
2	useEffect & Race Conditions	19/20
3	TypeScript API Response Bugs	19.5/20
4	Node.js Async Operations	19.5/20
	Total	77.5/80
Current performance: 96.875% 🥇
🚀 Challenge 5 – Database & Backend Logic Debugging
Ye Day 20 ka final challenge hoga.

Ismein hum ek real-world backend problem debug karenge:

Database update + asynchronous operations + data consistency.

Next challenge mein tumhe buggy Node.js code milega, jisme multiple database operations hain.

Pehle code analyze karna hoga, phir bugs identify karke fix karne honge.

Ready for the final challenge? 😎

code do
Let's go, Raj! 🔥 Day 20 ka final challenge.
Challenge 5 – Database & Backend Logic Debugging
Difficulty: Hard
Scenario
Tum ek e-commerce backend bana rahe ho. Jab user order place karta hai:
1. Product stock check hota hai.
2. Stock decrease hota hai.
3. Order database mein save hota hai.
4. Success response return hota hai.
Developer ne ye code likha hai:
const express = require("express");
const app = express();

app.use(express.json());

// Demo database
let products = [
  { id: 1, name: "Laptop", stock: 5, price: 50000 },
  { id: 2, name: "Mouse", stock: 10, price: 500 }
];

let orders = [];

app.post("/place-order", async (req, res) => {
  const { productId, quantity } = req.body;

  const product = products.find(p => p.id === productId);

  if (!product) {
    return res.status(404).json({
      message: "Product not found"
    });
  }

  if (product.stock < quantity) {
    return res.status(400).json({
      message: "Insufficient stock"
    });
  }

  await new Promise(resolve => setTimeout(resolve, 1000));

  product.stock -= quantity;

  const order = {
    id: orders.length + 1,
    productId,
    quantity,
    totalPrice: product.price * quantity
  };

  await new Promise(resolve => setTimeout(resolve, 500));

  orders.push(order);

  res.status(201).json({
    success: true,
    order
  });
});

app.listen(5000);
🧠 Your Tasks
Q1. Agar product stock 5 hai aur simultaneously 2 users quantity 4 ke orders place karte hain, toh kya problem ho sakti hai?

Q2. Stock decrease ho gaya, lekin order save karte waqt error aa gaya. Database mein kya inconsistency hogi?

Q3. orders.length + 1 se order ID generate karna production mein risky kyun hai?

Q4. Database transaction ka kya role hota hai? Ye stock aur order creation ko kaise safe bana sakta hai?

Q5. Race condition prevent karne ke liye database-level stock update kaise help karta hai?
Bonus Challenge 💻
Is code ko improve karo:
- Quantity validation (positive integer).
- Stock validation.
- Duplicate order ID problem ka solution.
- Race condition prevention.
- Error handling.
- Data consistency.
Important: Abhi code fix mat karna. Pehle Q1–Q5 ka reasoning explain karo. Tumhara answer review karne ke baad bonus implementation karenge. 😎

Q1. Do users 4-4 quantity order karein to?
Race condition. Dono request check ke time stock 5 dekhti hain aur pass ho jati hain. await ke baad dono 4 ghatati hain, to stock -3 ho jata hai: 5 items the, 8 bik gaye.
Q2. Stock ghat gaya, order save fail ho gaya?
Stock kam dikhega par order exist nahi karega. Inventory "gayab" ho jayegi. Is code mein try/catch bhi nahi hai, to client ko proper response tak nahi milega.
Q3. orders.length + 1 risky kyun?
Do requests same length padh sakti hain (ID generate aur push ke beech await hai), to duplicate ID banegi. Order delete hone, server restart ya multiple servers par bhi IDs repeat hongi. DB auto-increment ya UUID use karo.
Q4. Transaction ka role?
Stock update aur order insert ek unit ban jate hain: ya dono honge (COMMIT), ya koi nahi (ROLLBACK).
Q5. Database-level stock update?
sql
UPDATE products SET stock = stock - $1
WHERE id = $2 AND stock >= $1;
Check aur update ek hi atomic statement mein hote hain. Doosri request updated stock par condition check karti hai. 0 rows update huin matlab order reject.
Bonus: Improved code
js
const express = require("express");
const { randomUUID } = require("crypto");

const app = express();
app.use(express.json());

const products = [
  { id: 1, name: "Laptop", stock: 5, price: 50000 },
  { id: 2, name: "Mouse", stock: 10, price: 500 },
];
const orders = [];

const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

app.post("/place-order", async (req, res) => {
  const { productId, quantity } = req.body ?? {};

  if (![productId, quantity].every((n) => Number.isInteger(n) && n > 0)) {
    return res.status(400).json({
      message: "productId and quantity must be positive integers",
    });
  }

  const product = products.find((p) => p.id === productId);
  if (!product) {
    return res.status(404).json({ message: "Product not found" });
  }
  if (product.stock < quantity) {
    return res.status(409).json({ message: "Insufficient stock" });
  }

  // Check ke turant baad reserve karo, beech mein koi await nahi
  product.stock -= quantity;

  try {
    await sleep(1500); // fake DB delay

    const order = {
      id: randomUUID(),
      productId,
      quantity,
      totalPrice: product.price * quantity,
    };
    orders.push(order);

    return res.status(201).json({ success: true, order });
  } catch (error) {
    product.stock += quantity; // manual rollback
    console.error(error);
    return res.status(500).json({ message: "Internal server error" });
  }
});

app.listen(5000);
Raj! 🔥 Excellent! Day 20 ke final challenge mein tumne database concurrency ka important concept correctly understand kiya.

Especially Q5 ka SQL query — ye actual backend development mein use hone wala approach hai.
📝 Challenge 5 – Code Review
Question	Score
Q1 – Race Condition	2/2
Q2 – Data Inconsistency	2/2
Q3 – Duplicate IDs	2/2
Q4 – Database Transactions	2/2
Q5 – Atomic Stock Update	2/2
Bonus – Implementation	8.5/10
Total	18.5/20
🔍 Senior Developer Review
✅ 1. Race condition fix
Tumne ye important improvement ki:
product.stock -= quantity;
Isse pehle koi await nahi hai.

Node.js ke single-threaded JavaScript execution mein ye synchronous operation doosre request handler ke beech mein interrupt nahi hoga.

Isliye tumhare current in-memory example mein stock check aur decrement effectively atomic hain.

Good understanding!
⚠️ 2. Manual rollback limitation
Tumne:
catch (error) {
  product.stock += quantity;
}
Correctly rollback implement kiya hai.

Lekin imagine karo:
- Stock decrement successful.
- Server crash ho gaya.
- Order save hone se pehle process terminate ho gaya.
Tumhara catch execute hi nahi hoga.

Isliye real database mein transaction use karna better hai.
⚠️ 3. Important production improvement
Tumhara randomUUID() duplicate ID problem solve karta hai.

Lekin ek aur important issue hai:
const orders = [];
Agar server restart hota hai toh saare orders disappear ho jayenge.

Real application mein database persistence required hai.
⭐ 4. One more observation
Tumhara stock update:
product.stock -= quantity;
In-memory implementation ke liye acceptable hai.

Lekin multiple Node.js processes ya multiple servers hone par ye safe nahi hai.

Wahan database-level atomic update required hai:
UPDATE products
SET stock = stock - $1
WHERE id = $2
AND stock >= $1
RETURNING *;
Agar zero rows return hoti hain, toh stock insufficient hai ya product exist nahi karta.
🏆 Day 20 – Completed!
Tumne aaj ke saare five challenges complete kar liye.
Challenge	Topic	Score
1	React State & API Synchronization	19.5/20
2	useEffect & Race Conditions	19/20
3	TypeScript API Response Bugs	19.5/20
4	Node.js Async Operations	19.5/20
5	Database & Backend Logic	18.5/20
	Total	96/100
🥇 Final Score: 96%
Today's Skills Unlocked
React + TypeScript
- Derived State
- Stale Closures
- Race Conditions
- Debouncing
- AbortController
- Zod Runtime Validation
Node.js Backend
- Promise.all()
- Promise.allSettled()
- Async Error Handling
- Database Transactions
- Atomic Updates
- Stock Management
- Data Consistency