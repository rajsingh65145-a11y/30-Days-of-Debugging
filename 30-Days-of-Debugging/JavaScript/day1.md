🚀 DAY 1 — Debugging Basics
Today's Topic: How to Think Like a Developer

Aaj hum React + TypeScript fundamentals ke through debugging shuru karenge.
Concept 1: Bug vs Error
- Error: Jab program execution mein koi problem aati hai.
- Bug: Code mein koi logical ya implementation mistake hoti hai.
Example:
function add(a, b) {
    return a - b;
}

console.log(add(10, 20));
Output:
-10
Code successfully execute hua, koi error bhi nahi aaya.

Lekin expected output 30 tha.

This is a logical bug.
🧠 Challenge 1 — Find the Bug
Ab tumhari baari!
function calculateTotal(price, quantity) {
    const total = price + quantity;
    return total;
}

console.log(calculateTotal(100, 5));
Expected Output: 500

Actual Output: 105
Questions:
1. Code mein problem kya hai?
2. Actual output 105 kyun aa raha hai?
3. Is bug ko fix kaise karoge?
Important: Abhi code change mat karna. Pehle apni debugging thinking explain karo.

Senior developer ki tarah investigate karna shuru karo. 😎

code me problem ye hai ki const total = price *quantity hona chaiye tha 2.  105 isliye aa rha hai kyunki hmne 
  const total = price + quantity;   likha hai fix karn hai to ise const total = price *quantity  ye kar do
Excellent, Raj! 🔥 Your answer is 100% correct.

Let's review your debugging process.
✅ Evaluation
Question	Your Answer	Result
1. Problem kya hai?	+ ki jagah * hona chahiye	✅
2. 105 kyun aa raha hai?	100 + 5 = 105	✅
3. Fix kya hai?	Multiplication operator use karna	✅
Corrected Code
function calculateTotal(price, quantity) {
    const total = price * quantity; // Multiply price by quantity
    return total;
}

console.log(calculateTotal(100, 5));

// Output: 500
🧠 Senior Developer Observation
Tumne bug identify kar liya, lekin debugging mein ek aur important habit develop karni hai:

Root Cause Analysis

Professional developer sirf ye nahi bolta ki + ki jagah * hona chahiye.

Woh ye bhi investigate karta hai:
- Kya expected behaviour clearly defined tha?
- Kya wrong operator accidentally use hua?
- Kya test cases is bug ko pehle catch kar sakte the?
Your Score: 10/10 ⭐
🚀 DAY 1 — Challenge 2 (Easy)
Ab ek naya bug:
function checkAge(age) {
    if (age > 18) {
        return "Eligible";
    } else {
        return "Not Eligible";
    }
}

console.log(checkAge(18));
Expected Output: "Eligible"

Actual Output: "Not Eligible"
Tumhare Questions:
1. Bug exactly kahan hai?
2. checkAge(18) Not Eligible kyun return kar raha hai?
3. Isko fix kaise karoge?
Hint: > aur >= ke difference ke baare mein socho.

Ab investigate karo, Raj! 💪

ha to bug ye hai ki hum age>18 kar  rahe hai wo check karega ki agar age 18 se jayada hai tabhi eligible hoga   lekin hamne jo age pass kiya hai wo  age 18 hi hai to isiliye wo not eligible return karega fix karne ke liye hum function checkAge(age) {
    if (age >= 18) {
        return "Eligible";
    } else {
        return "Not Eligible";
    }
}

console.log(checkAge(18));
Excellent, Raj! 🔥 Tumne bug bilkul correctly identify kiya aur fix bhi sahi kiya.
✅ Code Review
Tumhara updated code:
function checkAge(age) {
    if (age >= 18) {
        return "Eligible";
    } else {
        return "Not Eligible";
    }
}

console.log(checkAge(18));
Output:
Eligible
🧠 Root Cause Analysis
Tumne ek important difference samjha:
Operator	Meaning	Example
>	Greater than	19 > 18 ✅
>=	Greater than or equal	18 >= 18 ✅
<	Less than	17 < 18 ✅
<=	Less than or equal	18 <= 18 ✅
Bug ka root cause: Condition mein > use kiya tha, jabki requirement ke according >= hona chahiye tha.
⭐ Score: 10/10
Abhi tak tumhari debugging approach achhi hai.

🚀 DAY 1 — Challenge 3 (Medium)
Ab thoda logically sochna padega.
function getDiscount(price) {
    let discount = 0;

    if (price >= 1000) {
        discount = 20;
    } 
    
    if (price >= 2000) {
        discount = 30;
    }

    return discount;
}

console.log(getDiscount(2500));
Expected Output: 30

Actual Output: 30

Wait! Output toh correct hai. Lekin code mein ek potential design issue hai.
Your Tasks:
1. Kya dono if conditions execute ho sakti hain?
2. Agar price = 2500 hai toh exactly kya execution hoga?
3. Kya is code ko better bana sakte ho?
Important: Abhi code change mat karna. Pehle execution flow explain karo.

Yahi actual debugging aur logical thinking develop karega. 💪

ha dono if condition execute ha hogi lekin let variable use hua hai to discount ki value overwrite ho jayegi  agar price 2500 hai to phela if condition execute hoga aur then dusra if condition execute hoga   function getDiscount(price) {
    if (price >= 2000) {
        return 30;
    } else if (price >= 1000) {
        return 20;
    }
    return 0;
}
Raj! 🔥 Excellent work. Tumne sirf bug identify nahi kiya, balki code ko bhi optimize kiya.
✅ Code Review
Tumhara updated code:
function getDiscount(price) {
    if (price >= 2000) {
        return 30;
    } else if (price >= 1000) {
        return 20;
    }

    return 0;
}

console.log(getDiscount(2500));
Output: 30 ✅
1. Tumhari understanding
Bilkul correct!

Jab price = 2500 hoga:
Execution	Condition	Result
First	2500 >= 2000	True
Second	2500 >= 1000	Execute nahi hogi
Return	30	Function terminate
2. Tumhara solution better kyun hai?
Original code mein:
- Dono independent if conditions execute ho sakti thi.
- discount variable ki value overwrite ho rahi thi.
- Unnecessary variable maintain karna pad raha tha.
Tumhare solution mein:
- else if use kiya.
- Unnecessary variable remove kar diya.
- return se directly result return kiya.
Ek important concept: return execute hote hi function terminate ho jata hai. Uske baad function ki remaining statements execute nahi hoti.
⭐ Day 1 Score
Challenge	Score
Challenge 1	10/10
Challenge 2	10/10
Challenge 3	10/10
Total	30/30
🧠 Senior Developer Challenge — Bonus
Ek final question:
function getDiscount(price) {
    if (price >= 2000) {
        return 30;
    } else if (price >= 1000) {
        return 20;
    }

    return 0;
}
Suppose company ki requirement change ho gayi:
- Price >= 2000 → 30% discount
- Price >= 1000 → 20% discount
- Price < 1000 → No discount
- Negative price → Invalid Price
Question: Tumhare current code mein negative price pass karne par kya output aayega?

Aur ise properly handle kaise karoge?

Pehle khud investigate karo. Solution abhi mat dekho. 😎

return 0 hoga agar negative value aayegi    function getDiscount(price) {
    if (price < 0) {
        return "Invalid Price";
    }

    if (price >= 2000) return 30;
    if (price >= 1000) return 20;
    return 0;
}
Raj! 🔥 Absolutely correct! Tumne negative price ka issue identify karke proper validation bhi add kar di.
✅ Code Review
Tumhara solution:
function getDiscount(price) {
    if (price < 0) {
        return "Invalid Price";
    }

    if (price >= 2000) return 30;
    if (price >= 1000) return 20;

    return 0;
}
1. Tumhara logic
Input	Output	Status
2500	30	✅
1500	20	✅
500	0	✅
0	0	✅
-500	Invalid Price	✅
2. Ek important concept seekho
Tumne yahan Guard Clause use kiya hai.
if (price < 0) {
    return "Invalid Price";
}
Guard Clause ka purpose invalid conditions ko starting mein hi handle karna hai.

Isse code clean aur readable banta hai.

Example: Agar user ki age negative hai, toh aage eligibility check karne ki zaroorat hi nahi.
3. Senior Developer Observation
Ek additional improvement possible hai.

Agar koi "hello" ya undefined pass kare toh current function unexpected behaviour de sakta hai.

Production code mein input validation bhi important hoti hai.

Abhi humne woh topic formally cover nahi kiya, isliye use next lessons ke liye rakhenge.