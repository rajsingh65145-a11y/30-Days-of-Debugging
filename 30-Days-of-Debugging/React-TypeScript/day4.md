📅 Day 10 – Advanced React + TypeScript Debugging
Today's focus: Real-world React bugs involving custom hooks, useRef, useEffect, and component lifecycle.

Aaj bhi approach same rahegi:
- Main buggy code dunga.
- Tum root cause identify karoge.
- Tum khud fix karoge.
- Main code review karke explain karunga.
Challenge 1 – Custom Hook Debugging 🐛
Ek developer ne reusable custom hook banaya hai jo window ka current width track karta hai.

Buggy Code:
import { useState, useEffect } from "react";

function useWindowWidth() {
    const [width, setWidth] = useState(window.innerWidth);

    useEffect(() => {
        window.addEventListener("resize", () => {
            setWidth(window.innerWidth);
        });
    }, []);

    return width;
}

function App() {
    const width = useWindowWidth();

    return (
        <div>
            <h1>Window Width: {width}px</h1>
        </div>
    );
}

export default App;
Reported Problems
1. Component unmount hone ke baad bhi resize listener active rehta hai.
2. Next.js jaise server-rendered environment mein error aa sakta hai.
3. Repeated mounting/unmounting se unnecessary listeners accumulate ho sakte hain.
Your Tasks
1. Minimum 2 actual bugs identify karo.
2. Har bug ka root cause explain karo.
3. Corrected useWindowWidth() hook likho.
4. Explain karo ki useEffect cleanup function kyun important hai.
Abhi sirf Challenge 1 solve karo. Baaki challenges tumhare answer ke baad. 💪

Bug 1: Cleanup function missing (memory leak)
Root cause: useEffect ke andar addEventListener use hua hai, lekin cleanup function return nahi kiya gaya. Isliye component unmount hone ke baad bhi listener window par attached rehta hai.

Aur ek subtle problem: listener ke liye anonymous arrow function pass kiya gaya hai. removeEventListener ko wahi same function reference chahiye hota hai, to inline anonymous function ko baad mein remove karna possible hi nahi hai. Yaani fix ke liye handler ko ek named variable mein rakhna padega.

Effect:
- Unmounted component par setWidth call hota rehta hai (stale closure + wasted work).
- Har mount par ek naya listener add hota hai, purana kabhi remove nahi hota, to repeated mount/unmount (route change, conditional rendering, React 18 StrictMode ka double-invoke) par listeners accumulate hote jaate hain. Ye aapka Problem 1 aur 3 hai.
Bug 2: window ka unguarded access (SSR crash)
Root cause: useState(window.innerWidth) ka initial value render phase mein evaluate hota hai. Next.js mein component pehle server par render hota hai, jahan Node.js environment hai aur window exist hi nahi karta. Result: ReferenceError: window is not defined.

Note: useEffect server par run nahi hota, to wahan window safe hai. Problem sirf useState ke initializer mein hai.
Bug 3 (bonus): Hydration mismatch ka risk
Agar sirf typeof window !== "undefined" guard laga ke server par 0 aur client par real width return karein, to server HTML (0px) aur client ka first render (1280px) alag honge, jisse hydration warning aati hai. Isliye best practice: initial state ko server-safe value (undefined ya 0) rakho aur mount ke baad useEffect mein real value set karo.
Corrected Hook
tsx
import { useState, useEffect } from "react";

function useWindowWidth(): number | undefined {
    // Server aur client ka first render same rahe (no hydration mismatch)
    const [width, setWidth] = useState<number | undefined>(undefined);

    useEffect(() => {
        const handleResize = () => setWidth(window.innerWidth);

        handleResize(); // mount hote hi actual width set karo

        window.addEventListener("resize", handleResize);

        // Cleanup: unmount par listener hatao
        return () => {
            window.removeEventListener("resize", handleResize);
        };
    }, []);

    return width;
}

function App() {
    const width = useWindowWidth();

    return (
        <div>
            <h1>Window Width: {width !== undefined ? `${width}px` : "Loading..."}</h1>
        </div>
    );
}

export default App;
Kya badla:
1. handleResize named function bana, taaki add aur remove dono mein same reference use ho.
2. return () => removeEventListener(...) cleanup add hua.
3. useState(undefined) se window ka render-time access hata, to SSR safe hua.
4. handleResize() ek baar turant call hota hai, taaki mount ke baad value sahi ho jaaye.
useEffect cleanup function kyun important hai
Cleanup function React ko batata hai ki effect ne jo side effect create kiya tha, use kaise undo karna hai. React ise do jagah call karta hai:
1. Component unmount hone par
2. Effect dobara run hone se pehle (jab dependencies change hon)
Raj, excellent work! Tumne sirf reported bugs nahi pakde, balki hydration mismatch bhi identify kiya. Ye important real-world React + Next.js debugging concept hai.
✅ Challenge 1 – Code Review
Area	Result
Missing cleanup	✅ Correct
Anonymous function reference issue	✅ Correct
SSR window error	✅ Correct
Hydration mismatch	✅ Correct
Named event handler	✅ Correct
Initial width inside effect	✅ Correct
Cleanup implementation	✅ Correct
2 Important Concepts
1. React Strict Mode

React 18+ development mode mein Strict Mode effects ka extra setup → cleanup → setup cycle chala sakta hai.

Tumhara cleanup implementation is cycle ko properly handle karta hai.

2. Cleanup sirf unmount par nahi hota.

Tumne correctly explain kiya:
- Component unmount hone par.
- Effect dobara execute hone se pehle.
Example:
useEffect(() => {
    console.log("Effect started");

    return () => {
        console.log("Effect cleaned up");
    };
}, [userId]);
Agar userId change hota hai, React pehle cleanup execute karega, phir naya effect run karega.
Challenge 1 Completed! 🎯
Challenge 2 – useRef Debugging
Ek developer ne button click hone par input field automatically focus karne ke liye useRef use kiya.

Buggy Code:
import { useRef } from "react";

function SearchBox() {
    const inputRef = useRef<HTMLInputElement>(null);

    const focusInput = () => {
        inputRef.current?.focus();
    };

    return (
        <div>
            <input type="text" placeholder="Search..." />

            <button onClick={focusInput}>
                Focus Input
            </button>
        </div>
    );
}

export default SearchBox;
Reported Problem
Button click karne par input focus nahi hota.
Your Tasks
1. Actual bug identify karo.
2. Root cause explain karo.
3. Corrected component likho.
4. Explain karo:
   - useRef kya store karta hai?
   - inputRef.current ka kya meaning hai?
   - useRef change hone par component re-render kyun nahi hota?
Tumhara turn, Raj. 💻

Bug
inputRef banaya gaya hai, lekin <input> se connect hi nahi kiya gaya. Input tag par ref={inputRef} missing hai.
Root cause
useRef(null) sirf ek khali dabba banata hai jiske andar current: null rakha hota hai. React ko kaise pata chalega ki is dabbe mein kaunsa DOM element daalna hai? Tum ref prop se batate ho.

Ab yahan kya ho raha hai:

tsx
const inputRef = useRef<HTMLInputElement>(null); // dabba bana: { current: null }

<input type="text" placeholder="Search..." />    // ref nahi diya, to dabba khali hi rahega
Button click par:

tsx
inputRef.current?.focus();
inputRef.current abhi bhi null hai. Optional chaining (?.) ki wajah se code crash nahi karta, bas chupchap kuch nahi karta. Isliye bug pakadna aur mushkil ho jata hai: na error, na focus.

Real-life example: Tumne ek khali parking slot (useRef) banaya, lekin gaadi (<input>) ko bola hi nahi ki "yahan park ho jao". Ab slot mein se gaadi start karne gaye to wahan kuch hai hi nahi.
Corrected component
tsx
import { useRef } from "react";

function SearchBox() {
    const inputRef = useRef<HTMLInputElement>(null);

    const focusInput = () => {
        inputRef.current?.focus();
    };

    return (
        <div>
            <input
                ref={inputRef}
                type="text"
                placeholder="Search..."
            />

            <button onClick={focusInput}>
                Focus Input
            </button>
        </div>
    );
}

export default SearchBox;
Sirf ek line badli: ref={inputRef}.
Concepts samjho
1. useRef kya store karta hai?
useRef ek plain object return karta hai is shape ka:

js
{ current: <koi bhi value> }
Isme tum kuch bhi rakh sakte ho: DOM element, timer ID, purani value, counter, etc. Khaas baat ye hai ki React har render par wahi same object deta hai. Component 100 baar re-render ho, inputRef ka object wahi rehta hai aur uski current value bachi rehti hai.

Do common use cases:
- DOM element ko pakadna (jaise yahan input ko focus karna)
- Aisi value store karna jo render ke beech yaad rakhni hai lekin screen par dikhani nahi (jaise setInterval ka ID)
2. inputRef.current ka meaning
current wo jagah hai jahan asli value rakhi hoti hai. Iska behaviour time ke saath badalta hai:
Kab	inputRef.current
Pehle render ke dauran (mount se pehle)	null
Mount hone ke baad (ref={inputRef} diya ho)	Asli <input> DOM element
Component unmount hone par	Wapas null
Jab current mein asli DOM element aa jata hai, tab tum us par normal browser methods chala sakte ho: .focus(), .blur(), .value, .scrollIntoView() waghera.

TypeScript mein useRef<HTMLInputElement>(null) ka matlab hai "ye ref ya to null hoga ya ek HTMLInputElement". Isliye ?. lagana padta hai, kyunki TypeScript ko pata hai ki current kabhi null bhi ho sakta hai.
3. useRef change hone par re-render kyun nahi hota?
useState aur useRef ka design alag purpose ke liye hai:
- setState(...) React ko signal deta hai: "data badla hai, UI dobara draw karo." Isliye re-render hota hai.
- ref.current = ... sirf ek normal JavaScript object ki property badalna hai. React ko isme koi signal nahi milta, kyunki wo is object ko watch hi nahi karta.
Dekho:

tsx
const [count, setCount] = useState(0);
const countRef = useRef(0);

setCount(count + 1);   // re-render hoga, screen update hogi
countRef.current += 1; // value badli, lekin re-render nahi, screen wahi purani
Ye intentional hai. Agar har ref change par re-render hota, to timer ID ya DOM element store karna bekaar ho jata. Ref ka kaam hai "chupke se yaad rakhna", state ka kaam hai "UI ko update karna."

Rule of thumb:
- Value screen par dikhani hai → useState
- Value sirf yaad rakhni hai ya DOM ko chhoona hai → useRef
Raj, Challenge 2 bhi correct! Tumne actual bug aur uska root cause accurately identify kiya. ✅
Code Review
Concept	Result
Missing ref prop	✅ Correct
inputRef.current	✅ Correct
Optional chaining ?.	✅ Correct
useRef object persistence	✅ Correct
Ref changes don't trigger render	✅ Correct
useState vs useRef	✅ Correct
Ek advanced clarification
useRef sirf DOM elements ke liye nahi hota.

Example: setInterval ka ID store karna:
const timerRef = useRef<ReturnType<typeof setInterval> | null>(null);

const startTimer = () => {
    timerRef.current = setInterval(() => {
        console.log("Running...");
    }, 1000);
};

const stopTimer = () => {
    if (timerRef.current) {
        clearInterval(timerRef.current);
    }
};
Yahan timer ID store karne ke liye state ki zarurat nahi hai, kyunki timer ID screen par display nahi karni.
Challenge 3 – useEffect Dependency Debugging 🐛
Ab ek realistic bug dekhte hain.

Buggy Code:
import { useState, useEffect } from "react";

interface User {
    id: number;
    name: string;
}

function UserProfile({ userId }: { userId: number }) {
    const [user, setUser] = useState<User | null>(null);

    useEffect(() => {
        const fetchUser = async () => {
            console.log("Fetching user...");

            const response = await fetch(
                `https://jsonplaceholder.typicode.com/users/${userId}`
            );

            const data = await response.json();

            setUser(data);
        };

        fetchUser();
    }, []);

    return (
        <div>
            {user ? <h2>{user.name}</h2> : <p>Loading...</p>}
        </div>
    );
}

export default UserProfile;
Reported Problem
1. Initially userId = 1 hai.
2. User dropdown se userId = 2 select karta hai.
3. Component ko new userId milta hai.
4. Lekin screen par purana user hi dikhta hai.
Your Tasks
1. Root cause identify karo.
2. Correct dependency array kya honi chahiye?
3. Agar userId change hota hai toh useEffect kaise behave karega?
4. Kya dependency array mein user bhi add karna chahiye? Why or why not?
Pehle khud debug karo. Full solution abhi mat dekhna. 💻

iske baad kitne aur question baaki hai day 10 me
Raj, Day 10 mein total 5 challenges planned hain.

Abhi tak:
- ✅ Challenge 1 – Custom Hooks & Cleanup
- ✅ Challenge 2 – useRef
- ⏳ Challenge 3 – useEffect Dependencies
Remaining: 3 challenges (Challenge 3, 4, 5).

Day 10 complete hone ke baad hum Day 11 par move karenge. 💪

useEffect ki dependency array khali ([]) hai, jabki effect ke andar userId use ho raha hai. Isliye userId badalne par effect dobara run hi nahi hota.
1. Root cause
Dependency array React ko batata hai: "Jab ye values badlein, tab effect dobara chalao."

tsx
useEffect(() => {
    fetch(`.../users/${userId}`);  // userId use ho raha hai
}, []);                            // lekin array mein nahi hai
[] ka matlab hai: "Sirf ek baar chalao, mount hone par." To flow ye bana:
1. Mount par userId = 1 ke saath fetch chala, user 1 aa gaya.
2. Dropdown se userId = 2 aaya, component re-render hua (naya prop mila).
3. Lekin React ne dekha dependency array khali hai, to effect skip kar diya.
4. user state mein abhi bhi purana data hai, isliye screen par purana user dikhta hai.
Ye stale closure problem bhi hai: effect ke andar ka userId hamesha pehle render wali value (1) pakde rehta hai.

Real-life example: Tumne ek alarm lagaya "subah 7 baje utha dena", lekin ye nahi bataya ki "agar plan badle to alarm bhi badal dena". Plan badal gaya, alarm purane time par hi baj raha hai.
2. Correct dependency array
tsx
useEffect(() => {
    const fetchUser = async () => {
        console.log("Fetching user...");

        const response = await fetch(
            `https://jsonplaceholder.typicode.com/users/${userId}`
        );

        const data = await response.json();

        setUser(data);
    };

    fetchUser();
}, [userId]); // <-- userId add kiya
Rule: Effect ke andar jo bhi prop, state ya function use ho raha hai jo render ke saath badal sakta hai, use dependency array mein daalo. Yahan sirf userId use ho raha hai (setUser React ka stable function hai, use daalna zaroori nahi).
3. userId change hone par effect kaise behave karega?
Fixed version mein:
Step	Kya hota hai
Mount (userId = 1)	"Effect chalta hai, ""Fetching user..."" log hota hai, user 1 aata hai"
Dropdown se userId = 2	Component re-render hota hai
React dependencies compare karta hai	1 !== 2, to badlav mila
Effect dobara chalta hai	Naya fetch, user 2 aata hai, setUser se screen update
userId same rahe (jaise parent ke kisi aur reason se re-render)	Effect skip hota hai
React Object.is se purani aur nayi values compare karta hai. Value same hai to effect nahi chalta.
4. Kya user ko dependency array mein daalna chahiye? Nahi.
Kyunki effect ke andar user read nahi ho raha, sirf setUser se likha ja raha hai. Aur daalne se infinite loop ban jaata hai:
effect chala -> setUser(data) -> user badla -> effect dobara chala
-> setUser(data) -> user badla -> effect dobara chala -> ...
Har fetch ka result naya object hota hai, to user har baar "badla hua" dikhega aur loop kabhi nahi rukega. Network requests bhi lagatar jaati rahengi.

Rule: Dependency array mein wo cheezein jaati hain jo effect ko chalane ki wajah hain (input), wo nahi jo effect set karta hai (output).
Bonus: ek aur chhupa hua bug (race condition)
Maan lo user jaldi se userId 1 -> 2 -> 3 badalta hai. Teen requests jaati hain, lekin network ka koi guarantee nahi ki wo usi order mein wapas aayen. Agar request 2 sabse baad mein pahunchi, to screen par user 2 dikhega jabki dropdown mein 3 select hai.

Fix: cleanup function se purani request ko "ignore" karo:

tsx
useEffect(() => {
    let ignore = false;

    const fetchUser = async () => {
        const response = await fetch(
            `https://jsonplaceholder.typicode.com/users/${userId}`
        );
        const data = await response.json();

        if (!ignore) {
            setUser(data); // sirf latest request ka result use hoga
        }
    };

    fetchUser();

    return () => {
        ignore = true; // userId badalne par purani request ignore
    };
}, [userId]);
Yahan cleanup wahi kaam kar raha hai jo pehle wale resize example mein dekha tha: naya effect chalne se pehle purane ko "band" karna.
Raj, Challenge 3 successfully completed! ✅

Tumhara explanation technically correct hai. Especially tumne user ko dependency mein add karne se infinite loop kyun ban sakta hai, ye accurately explain kiya.
Code Review
Concept	Result
Empty dependency array issue	✅
Stale closure	✅
[userId] dependency	✅
Object.is comparison	✅
user dependency se infinite loop	✅
Race condition	✅
Cleanup using ignore	✅
Ek additional improvement
Tumhare race-condition solution mein purani request network par chalti reh sakti hai. Sirf uska result ignore hota hai.

Better approach: AbortController.
useEffect(() => {
    const controller = new AbortController();

    const fetchUser = async () => {
        try {
            const response = await fetch(
                `https://jsonplaceholder.typicode.com/users/${userId}`,
                { signal: controller.signal }
            );

            if (!response.ok) {
                throw new Error("Failed to fetch user");
            }

            const data = await response.json();
            setUser(data);
        } catch (error) {
            if (error instanceof Error && error.name !== "AbortError") {
                console.error(error);
            }
        }
    };

    fetchUser();

    return () => controller.abort();
}, [userId]);
Isse previous request cancel ho sakti hai.
Day 10 Progress 📊
- ✅ Challenge 1 – Custom Hooks & Cleanup
- ✅ Challenge 2 – useRef
- ✅ Challenge 3 – useEffect Dependencies
- ⏳ Challenge 4
- ⏳ Challenge 5
Abhi 2 challenges baaki hain.

Next challenge mein useMemo, useCallback aur unnecessary re-renders ke real-world bugs debug karenge. 🔥

do
Let's go, Raj! 🔥
Challenge 4 – useMemo & useCallback Debugging
Ek developer ne expensive calculation optimize karne ke liye useMemo use kiya hai.
🐛 Buggy Code
import { useMemo, useState } from "react";

interface Product {
    id: number;
    name: string;
    price: number;
}

function ProductList() {
    const [products, setProducts] = useState<Product[]>([
        { id: 1, name: "Laptop", price: 50000 },
        { id: 2, name: "Mouse", price: 500 },
        { id: 3, name: "Keyboard", price: 1500 }
    ]);

    const [search, setSearch] = useState("");

    const filteredProducts = useMemo(() => {
        console.log("Filtering products...");

        return products.filter(product =>
            product.name.toLowerCase().includes(search.toLowerCase())
        );
    }, [search]);

    const updatePrice = () => {
        products[0].price = 60000;
        setProducts(products);
    };

    return (
        <div>
            <input
                value={search}
                onChange={e => setSearch(e.target.value)}
            />

            <button onClick={updatePrice}>
                Update Laptop Price
            </button>

            {filteredProducts.map(product => (
                <p key={product.id}>
                    {product.name} - ₹{product.price}
                </p>
            ))}
        </div>
    );
}

export default ProductList;
Reported Problems
1. Laptop ki price update karne par UI update nahi hota.
2. Products update hone ke baad bhi useMemo filtering dobara execute nahi karta.
3. Developer ne optimization lagayi hai, lekin output stale ho raha hai.
Your Tasks
1. Minimum 2 bugs identify karo.
2. Root cause explain karo.
3. Corrected updatePrice function likho.
4. Correct useMemo dependency array likho.
5. Explain karo: useMemo aur useCallback mein kya difference hai?
Important: Sirf dependency array change karna enough nahi hai. State mutation ka issue bhi fix karna hai.

Tumhara turn! 💻

Is code mein 2 main bugs hain, aur dono milke "stale UI" bana rahe hain.
Bug 1: State ko directly mutate kiya (updatePrice)
tsx
const updatePrice = () => {
    products[0].price = 60000; // purane array ke andar ka object badal diya
    setProducts(products);     // wahi same array wapas de diya
};
Root cause: React setProducts(...) ko call hone par purani aur nayi value ko Object.is se compare karta hai, yaani reference compare hota hai, andar ki values nahi.
- products[0].price = 60000 ne usi array ko andar se badal diya, array ka reference nahi badla.
- setProducts(products) ko wahi purana reference mila.
- React ne dekha: "same reference hai, kuch nahi badla" aur re-render skip kar diya.
Real-life example: Tumne apni diary ka ek page andar se likh ke badal diya, phir kisi ko diya aur bola "naya version hai". Diary wahi hai, to unhone dekha hi nahi ki andar kuch badla. React ko "nayi diary" chahiye, yaani naya array.

Rule: State kabhi directly mutate mat karo. Hamesha naya copy banao.
Bug 2: useMemo ki dependency array mein products missing hai
tsx
const filteredProducts = useMemo(() => {
    return products.filter(...)   // products use ho raha hai
}, [search]);                     // lekin array mein sirf search hai
Root cause: useMemo ke andar products aur search dono use ho rahe hain, lekin array mein sirf search hai. To useMemo sirf tab dobara calculate karta hai jab search badle. products badalne par purana cached result hi milta rehta hai. Ye wahi stale closure wali problem hai jo pichle useEffect example mein dekhi thi.
Dono bugs ka milkar effect
Dono ko ek saath dekho, tabhi poori problem samajh aati hai:
Situation	Kya hota hai
Sirf Bug 1 fix karo (naya array banao), Bug 2 nahi	Component re-render hoga, lekin useMemo cache wala purana filteredProducts hi dega. Price phir bhi purani dikhegi
Sirf Bug 2 fix karo ([products, search]), Bug 1 nahi	setProducts re-render hi trigger nahi karta, to useMemo ko chalne ka mauka hi nahi milta
Dono fix karo	Naya array, re-render, products badla, useMemo dobara chala, UI update
Isliye problem 3 (stale output) mein dono ka haath hai.

Ek aur chhoti baat: purana filteredProducts ke andar ke objects bhi wahi purane references hain. Agar sirf array copy karo lekin andar ka object mutate karo (jaise [...products] karke phir copy[0].price = ...), to bhi problem rahegi. Isliye jis object ko badalna hai, uski bhi copy banani hai.
Corrected code
updatePrice
tsx
const updatePrice = () => {
    setProducts(prev =>
        prev.map(product =>
            product.id === 1
                ? { ...product, price: 60000 } // naya object, nayi price
                : product                      // baaki same
        )
    );
};
Kya hua yahan:
- map hamesha naya array return karta hai.
- Jis product ka id === 1 hai uska { ...product, price: 60000 } se naya object bana.
- Baaki products waise ke waise (unka reference same, jo theek hai kyunki wo badle nahi).
- prev => ... (functional update) use kiya taaki hamesha latest state par kaam ho.
products[0] ki jagah id === 1 isliye use kiya kyunki index par depend karna fragile hai (list sort ho jaye to galat item badlega).
useMemo dependency array
tsx
const filteredProducts = useMemo(() => {
    console.log("Filtering products...");

    return products.filter(product =>
        product.name.toLowerCase().includes(search.toLowerCase())
    );
}, [products, search]); // <-- dono daale
Rule wahi hai: callback ke andar jo bhi state/prop use ho raha hai, wo array mein jayega.
Poora corrected component
tsx
import { useMemo, useState } from "react";

interface Product {
    id: number;
    name: string;
    price: number;
}

function ProductList() {
    const [products, setProducts] = useState<Product[]>([
        { id: 1, name: "Laptop", price: 50000 },
        { id: 2, name: "Mouse", price: 500 },
        { id: 3, name: "Keyboard", price: 1500 }
    ]);

    const [search, setSearch] = useState("");

    const filteredProducts = useMemo(() => {
        console.log("Filtering products...");

        return products.filter(product =>
            product.name.toLowerCase().includes(search.toLowerCase())
        );
    }, [products, search]);

    const updatePrice = () => {
        setProducts(prev =>
            prev.map(product =>
                product.id === 1
                    ? { ...product, price: 60000 }
                    : product
            )
        );
    };

    return (
        <div>
            <input
                value={search}
                onChange={e => setSearch(e.target.value)}
            />

            <button onClick={updatePrice}>
                Update Laptop Price
            </button>

            {filteredProducts.map(product => (
                <p key={product.id}>
                    {product.name} - ₹{product.price}
                </p>
            ))}
        </div>
    );
}

export default ProductList;
useMemo vs useCallback
Dono ka kaam ek hi hai: render ke beech kuch cheez yaad rakhna (cache karna) jab tak dependencies na badlein. Fark ye hai ki kya yaad rakhte hain.
	useMemo	useCallback
Kya cache karta hai	Function ka result (value)	Function khud
Kaise kaam karta hai	Function ko chalata hai aur return value yaad rakhta hai	Function ko chalata nahi, bas wahi same function reference deta hai
Return kya milta hai	Number, array, object, jo bhi calculate hua	Ek function
Kab use karein	Bhaari calculation (filter, sort) baar-baar na karni ho	Function ko child component ko prop mein dena ho (React.memo ke saath) ya useEffect dependency mein
Code mein dekho
tsx
// useMemo: result cache hota hai
const total = useMemo(() => expensiveCalc(items), [items]);
// total ek value hai (jaise 4500)

// useCallback: function cache hota hai
const handleClick = useCallback(() => {
    console.log("clicked");
}, []);
// handleClick ek function hai
Raj, Challenge 4 successfully completed! ✅

Tumne dono bugs correctly identify kiye aur unka combined effect bhi explain kiya. Especially ye observation important thi ki shallow array copy karna enough nahi hota agar nested object mutate kar rahe ho.
Code Review
Concept	Result
Direct state mutation	✅
useMemo missing dependency	✅
Stale cached value	✅
Immutable update with map()	✅
Functional state update	✅
useMemo vs useCallback	✅
Ek important clarification
useCallback function ko execute nahi karta, bas function reference cache karta hai.

Internally iska behavior approximately aisa hai:
useCallback(fn, dependencies);

// Conceptually similar to:
useMemo(() => fn, dependencies);
Aur yaad rakho: useMemo aur useCallback performance optimizations hain, correctness ke replacements nahi.
Day 10 – Final Challenge 5 🐛
React Component Lifecycle + State Synchronization
Ek developer ne user profile component banaya hai.
Buggy Code
import { useState } from "react";

interface User {
    id: number;
    name: string;
    email: string;
}

function UserProfile({ user }: { user: User }) {
    const [name, setName] = useState(user.name);
    const [email, setEmail] = useState(user.email);

    const handleSave = () => {
        console.log({
            name,
            email
        });
    };

    return (
        <div>
            <h2>{user.name}</h2>

            <input
                value={name}
                onChange={e => setName(e.target.value)}
            />

            <input
                value={email}
                onChange={e => setEmail(e.target.value)}
            />

            <button onClick={handleSave}>
                Save
            </button>
        </div>
    );
}

export default UserProfile;
Reported Problems
1. Initially component User 1 receive karta hai.
2. User 1 ka name edit karte hain.
3. Parent component ab User 2 pass karta hai.
4. Heading mein User 2 ka name aa jata hai.
5. Lekin input fields mein User 1 ka old data hi rehta hai.
Your Tasks
1. Root cause identify karo.
2. Explain karo useState(user.name) dobara execute kyun nahi hota jab prop change hota hai.
3. Is problem ko fix karne ke at least 2 approaches explain karo.
4. Kaunsa approach better hai aur kyun?
5. Kya useEffect se name aur email sync karna hamesha best solution hai?
Ye Day 10 ka final challenge hai. Iske baad Day 10 complete! 🚀

Bug
useState(user.name) ki value sirf pehle render par use hoti hai. Uske baad prop badalne par bhi state apni purani value pakde rehti hai. Heading user.name (prop) se aati hai, isliye update ho jaati hai, lekin inputs name (state) se chalte hain, isliye purane rehte hain.
1. Root cause
Ek hi component mein do alag sources hain:

tsx
<h2>{user.name}</h2>              {/* prop se, har render par fresh */}
<input value={name} ... />        {/* state se, sirf pehli baar prop se copy hua */}
Prop ko state mein copy karna hi asli galti hai. Isse "do sources of truth" ban jaate hain, aur React unhe apne aap sync nahi karta.

Real-life example: Tumne kisi ka phone number apni diary mein copy kar liya. Baad mein us dost ne number badal diya, lekin tumhari diary purani hi rahegi jab tak tum khud update na karo.
2. useState(user.name) dobara execute kyun nahi hota?
useState(initialValue) ka argument sirf initial value hai. React isse sirf tab use karta hai jab component mount hota hai (pehli baar screen par aata hai).

Re-render par kya hota hai:
Moment	Kya hota hai
Mount (User 1)	"useState(""Amit""), React ""Amit"" ko state mein rakhta hai"
User ne edit kiya	"State ""Amit Kumar"" ho gayi"
Parent ne User 2 pass kiya	"Component re-render hua, useState(""Priya"") likha to dikhta hai, lekin React argument ignore kar deta hai kyunki state pehle se exist karti hai"
Result	"name abhi bhi ""Amit Kumar"""
Important baat: React component ki identity position aur type se pehchanta hai. Parent ne bas prop badla, component wahi raha, to React ne use update kiya, naya mount nahi kiya. Isliye state reset nahi hui.
3. Fix ke approaches
Approach A: key prop (state reset karna)
Parent mein component ko user.id ki key do:

tsx
// Parent component
<UserProfile key={user.id} user={user} />
Component mein koi change nahi chahiye. Jab key badalti hai, React purane component ko unmount karke naya mount karta hai. Naya mount matlab useState dobara initial value se chalta hai, to User 2 ka data aata hai.
Approach B: useEffect se sync
tsx
useEffect(() => {
    setName(user.name);
    setEmail(user.email);
}, [user]);
Jab user badle, effect chalta hai aur state ko nayi value se overwrite kar deta hai.
Approach C: Prop-state copy hi hatao (bonus)
Agar edit karne ka concept zaroori nahi, to sirf prop se render karo. Lekin yahan user edit karta hai, to ye approach is case mein fit nahi baithti. Phir bhi yaad rakho: jahan copy ki zaroorat nahi, wahan copy mat karo.
4. Kaunsa approach better hai?
Approach A (key) better hai. Kyun:
Point	key	useEffect sync
Extra render	Nahi	Haan, pehle purani value se render, phir effect, phir dobara render
Flash of stale data	Nahi	Ek frame ke liye purana data dikh sakta hai
Code	Parent mein ek prop	Extra effect, dependency ka dhyan
Saari internal state reset	Haan, automatically	Sirf wahi jo tum manually set karo
Bugs ka chance	Kam	Zyada
React docs bhi yahi recommend karti hain: "jab different entity (alag user) dikhani ho, to key se state reset karo."

useEffect approach ka ek aur nuksan: agar user object parent har render par naya bana ke deta hai (jaise user={{...}}), to effect har render par chalega aur user ke typed changes overwrite ho jaayenge. Ye ek naya bug ban jaata hai.
5. Kya useEffect sync hamesha best hai? Nahi.
Ye ek commonly galat pattern hai. React docs ise "You Might Not Need an Effect" mein discourage karti hain.

Problems:
1. Extra render: render, effect, setState, phir se render. Wasteful hai.
2. Stale flash: pehle ek render purani state se hota hai, tab tak screen par galat data dikh sakta hai.
3. User ka edit overwrite ho sakta hai: agar dependency [user] hai aur object ka reference badalta rahe, to typing ke beech data reset ho jaayega.
4. Zyada state hone par messy: 10 fields ho to 10 setX likhne padenge.
Kab useEffect theek hai? Jab tum kisi external system se sync kar rahe ho (API, WebSocket, DOM). Prop se state sync karna external system nahi hai, wo React ke andar ki baat hai, isliye wahan key ya "derived state" use karo.
Corrected code (recommended)
tsx
// Parent
function Parent({ users }: { users: User[] }) {
    const [selected, setSelected] = useState(users[0]);

    return (
        <UserProfile key={selected.id} user={selected} />
    );
}
tsx
// UserProfile: koi change nahi, sirf cleanup ke liye heading ko bhi state se jodna optional
function UserProfile({ user }: { user: User }) {
    const [name, setName] = useState(user.name);
    const [email, setEmail] = useState(user.email);

    const handleSave = () => {
        console.log({ id: user.id, name, email });
    };

    return (
        <div>
            <h2>{user.name}</h2>

            <input value={name} onChange={e => setName(e.target.value)} />
            <input value={email} onChange={e => setEmail(e.target.value)} />

            <button onClick={handleSave}>Save</button>
        </div>
    );
}
Raj, Day 10 successfully completed! 🎉

Tumne final challenge bhi accurately solve kiya. Especially key approach aur useEffect synchronization ke differences ko achhe se explain kiya.
✅ Final Challenge – Code Review
Concept	Result
useState initial value behavior	✅
Props vs State	✅
Component identity	✅
key se state reset	✅
useEffect synchronization	✅
Unnecessary effects	✅
Stale data problem	✅
Ek important clarification
Tumhara statement:
key approach better hai.

Is particular scenario mein correct hai, kyunki different user select hone par poora form reset karna hai.

Lekin agar requirement hoti ki user change hone par kuch local state preserve rahe, toh key se poora component reset karna suitable nahi hota.

Golden rule: Different entity = consider key. External system synchronization = consider useEffect.
🏆 Day 10 Complete!
Aaj tumne ye concepts debug kiye:
1. Custom Hooks and Cleanup
2. useRef and DOM manipulation
3. useEffect dependencies
4. Race conditions and AbortController
5. useMemo and useCallback
6. State mutation and stale values
7. Component identity and key
8. Props vs State synchronization