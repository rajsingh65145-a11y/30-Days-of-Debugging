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