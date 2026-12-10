Aaj se hum React + TypeScript debugging par focus karenge.
🐛 Day 9 – React + TypeScript Debugging
Aaj ka focus
1. TypeScript errors in React components.
2. useState type inference bugs.
3. Props and interface mismatches.
4. React hooks debugging.
5. Complete component debugging.
Hum ek-ek challenge solve karenge. Pehle tum investigate karoge; hints sirf maangne par milenge.
Challenge 1 – Easy: useState Type Inference
Ek developer ne React + TypeScript mein users list banayi:
import { useState } from "react";

function Users() {
    const [users, setUsers] = useState([]);

    const addUser = () => {
        setUsers([
            ...users,
            {
                id: 1,
                name: "Raj"
            }
        ]);
    };

    return (
        <div>
            <button onClick={addUser}>Add User</button>

            {users.map(user => (
                <p key={user.id}>{user.name}</p>
            ))}
        </div>
    );
}

export default Users;
🐞 Reported Problem
VS Code mein TypeScript errors aa rahe hain:
- Type '{ id: number; name: string; }' is not assignable...
- Property 'id' does not exist...
- Property 'name' does not exist...
Tumhara task
1. useState([]) mein actual problem kya hai?
2. TypeScript users ka type kaise determine kar raha hai?
3. interface ya type use karke bug fix karo.
4. Corrected component likho.
Remember: Sirf error fix nahi karna, samajhna hai ki TypeScript ne ye error generate kyun kiya. 💻

1. useState([]) mein actual problem kya hai?
Jab tum useState([]) likhte ho, to TypeScript ke paas array ke andar kya aayega iski koi information nahi hoti. Isliye wo type infer karta hai never[], yaani "aisa array jisme kuch bhi daalna allowed nahi hai".

Is wajah se setUsers([...users, { id: 1, name: "Raj" }]) mein error aata hai, kyunki tum never[] mein object daalne ki koshish kar rahe ho. Aur users.map(user => ...) mein user ka type never ban jata hai, isliye user.id aur user.name pe "Property does not exist" aata hai (never type pe koi property hoti hi nahi).
2. TypeScript users ka type kaise determine kar raha hai?
TypeScript sirf initial value dekhta hai. Empty array [] se wo element type nahi nikal sakta, to wo sabse strict type le leta hai: never[].

Agar initial value [{ id: 1, name: "Raj" }] hoti, to wo { id: number; name: string }[] infer kar leta. Empty array mein ye inference possible nahi, isliye generic type explicitly dena padta hai: useState<User[]>([]).
3. Fix: interface ya type ke saath
Pehle ek User shape define karo:

ts
interface User {
    id: number;
    name: string;
}
(type User = { id: number; name: string; } bhi bilkul same kaam karega. Object shapes ke liye dono chalte hain.)

Phir useState ko generic do:

ts
const [users, setUsers] = useState<User[]>([]);
4. Corrected component
tsx
import { useState } from "react";

interface User {
    id: number;
    name: string;
}

function Users() {
    const [users, setUsers] = useState<User[]>([]);

    const addUser = () => {
        setUsers([
            ...users,
            {
                id: Date.now(),
                name: "Raj"
            }
        ]);
    };

    return (
        <div>
            <button onClick={addUser}>Add User</button>

            {users.map(user => (
                <p key={user.id}>{user.name}</p>
            ))}
        </div>
    );
}

export default Users;
Perfect, Raj! 👏 Tumne never[] ka concept correctly explain kiya aur implementation bhi sahi hai.
🔍 Ek important clarification
Tumne kaha ki TypeScript empty array ko never[] infer karta hai.

Ye common behaviour hai, especially React ke useState([]) mein strict TypeScript configurations ke saath. Lekin TypeScript inference context aur compiler settings ke according vary kar sakta hai.

Isliye explicit generic dena best practice hai:
const [users, setUsers] = useState<User[]>([]);
Tumhare solution mein ek achha improvement
id: Date.now()
Pehle hardcoded id: 1 tha. Ab har click par generally unique ID generate hogi.
🐛 Day 9 – Challenge 2 (Medium)
Props Type Mismatch
Ek developer ne reusable UserCard component banaya:

UserCard.tsx
interface User {
    id: number;
    name: string;
    email: string;
}

interface UserCardProps {
    user: User;
    onDelete: (id: number) => void;
}

function UserCard({ user, onDelete }: UserCardProps) {
    return (
        <div>
            <h3>{user.name}</h3>
            <p>{user.email}</p>

            <button onClick={() => onDelete(user.id)}>
                Delete
            </button>
        </div>
    );
}

export default UserCard;
App.tsx
import UserCard from "./UserCard";

function App() {
    const user = {
        id: 1,
        name: "Raj",
        email: "raj@example.com"
    };

    const handleDelete = (id: string) => {
        console.log("Deleting user:", id);
    };

    return (
        <UserCard
            user={user}
            onDelete={handleDelete}
        />
    );
}

export default App;
🐞 Reported Problem
TypeScript error aa raha hai:
Type '(id: string) => void' is not assignable to type
'(id: number) => void'
Tumhara task
1. Error ka root cause explain karo.
2. UserCardProps mein callback ka type kya indicate karta hai?
3. handleDelete mein kya change karoge?
4. Corrected App.tsx likho.
5. Agar onDelete ko optional prop bana dein, toh component mein kya changes karne padenge?
Pehle khud debug karo. 💻

1. Error ka root cause
UserCardProps mein promise hai ki onDelete aisa function hoga jo number type ka id receive karega:

ts
onDelete: (id: number) => void;
Lekin App.tsx mein handleDelete ne id ko string declare kiya hai. UserCard andar se onDelete(user.id) call karta hai, aur user.id ek number hai. Agar TypeScript ye allow kar deta, to runtime pe tumhara function string expect karta aur use number milta (jaise id.toUpperCase() jaisa kuch likha hota to crash ho jata). Isliye TypeScript parameter types ka mismatch pakad leta hai.
2. Callback ka type kya indicate karta hai?
ts
onDelete: (id: number) => void;
Ye ek contract hai:
- (id: number): parent jo bhi function pass kare, wo ek number argument accept kare.
- => void: function ka return value child ignore karega (kuch bhi return kare, koi farak nahi).
Yaani child (UserCard) parent ko bol raha hai: "Main tumhe user ki number id dunga, tum batao delete karna hai to kaise."
3. handleDelete mein kya change karoge?
Parameter type ko User.id ke type se match karo, yaani string ki jagah number:

ts
const handleDelete = (id: number) => {
    console.log("Deleting user:", id);
};
Ulta (User.id ko string banana) tab karna jab tumhara backend sach mein string ids (jaise UUID) deta ho. Wahan User interface, UserCardProps aur data, sab jagah ek saath badalna padega. Source of truth hamesha data ka shape hona chahiye, handler ka nahi.
4. Corrected App.tsx
tsx
import UserCard from "./UserCard";

function App() {
    const user = {
        id: 1,
        name: "Raj",
        email: "raj@example.com"
    };

    const handleDelete = (id: number) => {
        console.log("Deleting user:", id);
    };

    return (
        <UserCard
            user={user}
            onDelete={handleDelete}
        />
    );
}

export default App;
Bonus (best practice): User interface ko ek shared file (jaise types.ts) mein export karo aur App.tsx mein const user: User = {...} likho, taaki object shape galat hone pe error wahin pakda jaye.
5. onDelete ko optional banana
Props mein ? lagao:

tsx
interface UserCardProps {
    user: User;
    onDelete?: (id: number) => void;
}
Ab onDelete ka type ((id: number) => void) | undefined ho gaya, to direct onDelete(user.id) call karne pe error aayega (Cannot invoke an object which is possibly 'undefined'). Do tarike hain:

Option A: optional chaining (sabse clean)

tsx
<button onClick={() => onDelete?.(user.id)}>
    Delete
</button>
Raj, excellent! Tumne callback props ka concept accurately explain kiya hai. Especially tumhara source of truth should be data shape wala point important hai. 👏

Tumhare answers 1–4 correct hain.
🔍 Challenge 2 – Point 5 ka ek additional consideration
Tumne optional chaining use ki:
<button onClick={() => onDelete?.(user.id)}>
    Delete
</button>
Ye bilkul correct hai.

Lekin ek UX issue hai: agar onDelete provide nahi kiya gaya, toh Delete button phir bhi visible rahega, bas click karne par kuch nahi hoga.

Alternative:
{onDelete && (
    <button onClick={() => onDelete(user.id)}>
        Delete
    </button>
)}
Is approach mein callback absent hone par button render hi nahi hoga.
🐛 Day 9 – Challenge 3 (Medium-Hard)
useEffect + TypeScript + API Fetching
Ek developer ne users fetch karne ke liye component banaya:
import { useEffect, useState } from "react";

interface User {
    id: number;
    name: string;
}

function Users() {
    const [users, setUsers] = useState<User[]>([]);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        fetch("https://jsonplaceholder.typicode.com/users")
            .then(res => res.json())
            .then(data => {
                setUsers(data);
                setLoading(false);
            });
    }, [users]);

    if (loading) {
        return <p>Loading...</p>;
    }

    return (
        <div>
            {users.map(user => (
                <p key={user.id}>{user.name}</p>
            ))}
        </div>
    );
}

export default Users;
🐞 Reported Problems
1. API baar-baar call ho rahi hai.
2. Kabhi API fail hone par loading screen permanently visible rehti hai.
3. TypeScript API response ke actual structure ko verify nahi kar raha.
Tumhara task
1. useEffect dependency array mein kya problem hai?
2. users update hone par effect dobara kyun execute hota hai?
3. Error handling aur loading state kaise fix karoge?
4. API response ko TypeScript mein properly type kaise karoge?
5. Complete corrected component likho.
Is challenge mein React aur TypeScript dono ka debugging use karna hai. 💻

1. useEffect dependency array mein kya problem hai?
tsx
useEffect(() => { ... }, [users]);
Effect ke andar tum setUsers(data) call kar rahe ho, aur dependency array mein users hai. Yaani effect apne hi trigger ko update kar raha hai. Ye ek infinite loop hai.

Is effect ko users pe depend karne ki zaroorat hi nahi. Wo sirf mount pe ek baar data fetch karta hai, to dependency array empty hona chahiye: [].
2. users update hone par effect dobara kyun execute hota hai?
React har render ke baad dependency array ke values ko pichli render se compare karta hai (Object.is se). Agar koi value change hui, to effect dobara chalta hai.

Flow ye hai:
1. Component mount hota hai, effect chalta hai, fetch hota hai.
2. setUsers(data) se users ki value badalti hai, kyunki data ek naya array (naya reference) hai.
3. Re-render hota hai, React dekhta hai users badal gaya, to effect phir se chalta hai.
4. Phir fetch, phir setUsers(newArray), phir naya reference... aur ye chalta rehta hai.
Yahan tak ki agar API same data hi de, tab bhi har baar naya array object banta hai, to React ko hamesha "change" dikhta hai.
3. Error handling aur loading state kaise fix karoge?
Problem: Agar fetch fail ho jaye, to .then ke andar setLoading(false) kabhi execute nahi hota, isliye "Loading..." hamesha dikhta rehta hai. Saath mein fetch HTTP errors (404, 500) pe reject nahi karta, wo sirf network failure pe reject karta hai. Isliye res.ok manually check karna padta hai.

Fix:
- async/await ke saath try / catch / finally use karo.
- res.ok check karo aur error throw karo.
- setLoading(false) ko finally mein rakho, taaki success ya failure dono mein chale.
- Ek alag error state rakho UI mein dikhane ke liye.
4. API response ko TypeScript mein properly type kaise karoge?
res.json() ka return type Promise<any> hota hai. any hone ki wajah se setUsers(data) bina kisi check ke compile ho jata hai, chahe data ka shape kuch bhi ho. Yahi teesra problem hai.

Do level ki safety hoti hai:

Level 1: Type assertion (compile-time only)

tsx
const data = (await res.json()) as User[];
Ye TypeScript ko sirf bolta hai "trust me". Agar API ka shape badal gaya, to runtime pe koi check nahi hoga.

Level 2: Runtime validation (actual verification)

Real verification ke liye Zod jaisi library use hoti hai:

tsx
import { z } from "zod";

const UserSchema = z.object({
    id: z.number(),
    name: z.string(),
});
const UsersSchema = z.array(UserSchema);

type User = z.infer<typeof UsersSchema>[number];

const data = UsersSchema.parse(await res.json());
parse galat shape pe error throw karta hai, jo hamare catch mein pakda jayega. Aur z.infer se type automatically schema se aata hai, to interface alag se likhne ki zaroorat nahi. (Zod by default extra fields, jaise email, address, strip kar deta hai, to JSONPlaceholder ke bade response se koi problem nahi.)

Practice ke liye Level 1 theek hai; production code mein Level 2 better hai.
5. Complete corrected component
Yahan main Level 1 (assertion) use kar raha hoon taaki koi extra library na chahiye:

tsx
import { useEffect, useState } from "react";

interface User {
    id: number;
    name: string;
}

function Users() {
    const [users, setUsers] = useState<User[]>([]);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState<string | null>(null);

    useEffect(() => {
        const controller = new AbortController();

        const fetchUsers = async () => {
            try {
                const res = await fetch(
                    "https://jsonplaceholder.typicode.com/users",
                    { signal: controller.signal }
                );

                if (!res.ok) {
                    throw new Error(`Request failed: ${res.status}`);
                }

                const data = (await res.json()) as User[];
                setUsers(data);
            } catch (err) {
                if (err instanceof DOMException && err.name === "AbortError") {
                    return; // component unmount ho gaya, ignore karo
                }
                setError(
                    err instanceof Error ? err.message : "Something went wrong"
                );
            } finally {
                if (!controller.signal.aborted) {
                    setLoading(false);
                }
            }
        };

        fetchUsers();

        return () => controller.abort();
    }, []);

    if (loading) {
        return <p>Loading...</p>;
    }

    if (error) {
        return <p>Error: {error}</p>;
    }

    return (
        <div>
            {users.map(user => (
                <p key={user.id}>{user.name}</p>
            ))}
        </div>
    );
}

export default Users;
Raj, this was a very strong solution. 🔥 Tumne React debugging ke saath TypeScript runtime safety bhi cover kar li.

Tumhare solution mein 3 particularly important concepts hain:
1. Object.is() aur reference comparison
Bilkul correct. API se har baar naya array aane par reference change hota hai, chahe andar ka data same ho.

Isi wajah se [users] infinite fetching trigger kar sakta hai.
2. Type Assertion vs Runtime Validation
Ye distinction bahut important hai:
Type Assertion	Zod Validation
Compile-time information	Runtime validation
as User[]	UsersSchema.parse(data)
Data verify nahi karta	Actual data verify karta hai
Extra library nahi chahiye	Zod install karna padega
Ek important clarification: response.json() ko TypeScript generally any type deta hai. Isliye assertion bina actual verification ke compiler ko satisfy kar sakti hai.
3. AbortController
Tumne cleanup bhi implement kiya:
return () => controller.abort();
Iska benefit:
- Component unmount hone par pending request cancel.
- Unnecessary network work avoid.
- Stale requests se hone wale issues reduce.
Tumhara finally mein abort check bhi appropriate hai.
Ek subtle improvement
Tumhare code mein:
if (!controller.signal.aborted) {
    setLoading(false);
}
Ye correct hai. Lekin agar request abort ho jaati hai, loading state true reh sakti hai. Is case mein component unmount ho raha hota hai, isliye practically problem nahi hai.

Development mein React StrictMode ke kaaran mount effect ka extra setup-cleanup cycle bhi dekhne ko mil sakta hai. Isse actual production infinite loop samajhne ki galti mat karna.
🐛 Day 9 – Challenge 4 (Hard)
React State + TypeScript + Stale Closure
Ek developer ne search functionality implement ki:
import { useState } from "react";

function SearchUsers() {
    const [search, setSearch] = useState("");
    const [users, setUsers] = useState<string[]>([
        "Raj",
        "Harsh",
        "Rahul",
        "Aman"
    ]);

    const handleSearch = () => {
        setUsers(
            users.filter(user =>
                user.toLowerCase().includes(search.toLowerCase())
            )
        );
    };

    const resetSearch = () => {
        setSearch("");
        setUsers(["Raj", "Harsh", "Rahul", "Aman"]);
    };

    return (
        <div>
            <input
                value={search}
                onChange={e => setSearch(e.target.value)}
                placeholder="Search users..."
            />

            <button onClick={handleSearch}>Search</button>
            <button onClick={resetSearch}>Reset</button>

            {users.map(user => (
                <p key={user}>{user}</p>
            ))}
        </div>
    );
}

export default SearchUsers;
🐞 Reported Problems
1. Ek baar search karne ke baad doosra search properly work nahi karta.
2. Search results permanently original users ko replace kar dete hain.
3. Reset button work karta hai, lekin code unnecessarily complicated hai.
Tumhara task
1. Main logical bug identify karo.
2. users state ko filter karna yahan problematic kyun hai?
3. Original users aur filtered users ko kaise manage karoge?
4. Kya useMemo yahan useful ho sakta hai?
5. Corrected component likho.
Is challenge mein React state design aur derived state ka concept samajhna hai. 💻

1. Main logical bug
handleSearch filtered result ko users state mein hi overwrite kar deta hai. Matlab original list hamesha ke liye kho jaati hai, aur agle search mein filter sirf pichle result pe chalta hai.

Example: "ra" search karo to ["Raj", "Rahul"] bachte hain. Ab "Harsh" search karo to wo ["Raj", "Rahul"] mein dhoondhega, aur Harsh wahan hai hi nahi, isliye empty result aayega.
2. users state ko filter karna problematic kyun hai?
Kyunki users ek hi state do kaam kar raha hai: source data bhi aur displayed data bhi. Filter karte hi source data destroy ho jata hai. Wapas laane ke liye hard-coded list dobara likhni padti hai (resetSearch mein jo duplicate array hai), jo ek aur bug ka source hai: kal ko ek jagah naya user add kiya aur doosri jagah bhul gaye.
3. Original aur filtered users kaise manage karoge?
Rule: jo cheez kisi aur state se calculate ho sakti hai, use state mein mat rakho.
- users ko original list rakho, kabhi modify mat karo (ya component ke bahar constant bana do, kyunki ye badalti nahi).
- Filtered list ko render ke time pe derive karo: users.filter(...).
- Ab handleSearch aur Search button ki zaroorat hi nahi, kyunki input type karte hi list live filter ho jati hai.
- Reset sirf setSearch("") hoga, kyunki search khali hone par filter sab kuch dikha deta hai.
Agar tumhe "Search button dabane par hi filter ho" wala behaviour chahiye, to do state rakho: search (input ka text) aur query (button dabane pe set hone wala). Filter query pe chalega.
4. Kya useMemo useful hai?
Yahan nahi, kam se kam abhi. 4 items ki list filter karna nanoseconds ka kaam hai, aur useMemo khud bhi overhead aur extra code lata hai.

useMemo tab sochna jab:
- list bahut badi ho (hazaaron items) ya filter logic heavy ho, aur profiling mein slowness dikhe,
- ya derived value ko child component mein prop ki tarah pass karna ho jo React.memo use karta hai (reference stable chahiye).
Pehle simple code likho, slowness measure karo, tab optimize karo.
5. Corrected component
tsx
import { useState } from "react";

const USERS: string[] = ["Raj", "Harsh", "Rahul", "Aman"];

function SearchUsers() {
    const [search, setSearch] = useState("");

    const filteredUsers = USERS.filter(user =>
        user.toLowerCase().includes(search.trim().toLowerCase())
    );

    return (
        <div>
            <input
                value={search}
                onChange={e => setSearch(e.target.value)}
                placeholder="Search users..."
            />

            <button onClick={() => setSearch("")}>Reset</button>

            {filteredUsers.length === 0 ? (
                <p>No users found</p>
            ) : (
                filteredUsers.map(user => (
                    <p key={user}>{user}</p>
                ))
            )}
        </div>
    );
}

export default SearchUsers;
Raj, excellent! Tumne is challenge ka actual concept pakad liya: Derived State vs Source State. 🔥

Tumhara corrected component clean hai aur unnecessary state bhi remove kar di.
3 important observations
1. Single source of truth
const USERS = ["Raj", "Harsh", "Rahul", "Aman"];
Original data alag rakha aur filtered data calculate kiya. Isse original list kabhi destroy nahi hoti.

2. Derived State
const filteredUsers = USERS.filter(user =>
    user.toLowerCase().includes(search.trim().toLowerCase())
);
Filtered users ko useState mein store karne ki zaroorat nahi, kyunki wo USERS aur search se calculate ho sakte hain.

3. useMemo

Tumhara decision correct hai. Har jagah useMemo lagana optimization nahi hota. Pehle performance problem identify karo, phir optimize karo.
Day 9 – Challenge 5 (Hard)
Complete React + TypeScript Component Debugging
Ab ek realistic component debug karte hain.

Developer ne Todo application banayi hai:
import { useState } from "react";

interface Todo {
    id: number;
    title: string;
    completed: boolean;
}

function TodoApp() {
    const [todos, setTodos] = useState<Todo[]>([]);
    const [title, setTitle] = useState("");

    const addTodo = () => {
        const newTodo = {
            id: Date.now(),
            title: title,
            completed: false
        };

        todos.push(newTodo);
        setTodos(todos);

        setTitle("");
    };

    const toggleTodo = (id: number) => {
        const todo = todos.find(todo => todo.id === id);

        if (todo) {
            todo.completed = !todo.completed;
            setTodos(todos);
        }
    };

    const deleteTodo = (id: number) => {
        todos.filter(todo => todo.id !== id);
    };

    return (
        <div>
            <input
                value={title}
                onChange={e => setTitle(e.target.value)}
            />

            <button onClick={addTodo}>Add Todo</button>

            {todos.map(todo => (
                <div key={todo.id}>
                    <span>{todo.title}</span>

                    <button onClick={() => toggleTodo(todo.id)}>
                        {todo.completed ? "Completed" : "Pending"}
                    </button>

                    <button onClick={() => deleteTodo(todo.id)}>
                        Delete
                    </button>
                </div>
            ))}
        </div>
    );
}

export default TodoApp;
🐞 Reported Problems
1. Add button click karne par Todo kabhi-kabhi render nahi hota.
2. Toggle button click karne par UI update nahi hota.
3. Delete button click karne par Todo delete nahi hota.
4. Empty title ke saath bhi Todo add ho raha hai.
5. Rapid clicks par unexpected state behaviour ho sakta hai.
Tumhara task
- Minimum 5 bugs identify karo.
- Har bug ka root cause explain karo.
- Complete corrected component likho.
- Explain karo ki React state ko directly mutate kyun nahi karna chahiye.
Ye Day 9 ka final challenge hai. Iske baad hum Day 10 par move karenge. 🚀

Bugs aur unke root causes
Bug 1: todos.push(newTodo) (state mutation)

push original array ko hi modify karta hai. Phir setTodos(todos) mein wahi same reference jata hai. React Object.is(old, new) se compare karta hai, dono same hain, to wo samajhta hai "kuch badla hi nahi" aur re-render skip kar deta hai. Isliye Todo "kabhi-kabhi" dikhta hai (jab koi aur state change, jaise setTitle(""), re-render trigger kar de, tab dikh jata hai).

Bug 2: toggleTodo mein todo.completed = !todo.completed

Yahan bhi object ko directly mutate kiya, aur setTodos(todos) mein same array reference gaya. Data to badal gaya, lekin React ko pata hi nahi chala, isliye UI update nahi hota.

Bug 3: deleteTodo mein filter ka result use hi nahi hua

filter naya array return karta hai, original ko touch nahi karta. Yahan return value kahin store ya setTodos mein pass nahi hui, aur function kuch return bhi nahi karta. To ye line effectively kuch nahi karti.

Bug 4: Empty title validation nahi hai

addTodo mein koi check nahi hai, to "" ya sirf spaces "   " wala todo bhi add ho jata hai.

Bug 5: Stale state (rapid clicks)

addTodo closure mein jo todos hai wo us render ki snapshot hai. Agar ek hi render cycle mein state kai baar update ho (rapid clicks, batching), to har call purani todos se start hoti hai aur updates kho sakte hain. Fix: functional update setTodos(prev => ...), jo hamesha latest state deta hai.

Bug 6 (bonus): Enter key support nahi

Input mein Enter dabane par todo add nahi hota. Ye bug nahi, UX improvement hai, lekin ek <form> se free mein mil jata hai.

Bug 7 (bonus): Toggle button ka label confusing hai

Button pe "Completed"/"Pending" status dikhta hai, action nahi. Checkbox zyada natural hai.
Corrected component
tsx
import { useState } from "react";

interface Todo {
    id: number;
    title: string;
    completed: boolean;
}

function TodoApp() {
    const [todos, setTodos] = useState<Todo[]>([]);
    const [title, setTitle] = useState("");

    const addTodo = (e: React.FormEvent<HTMLFormElement>) => {
        e.preventDefault();

        const trimmed = title.trim();
        if (!trimmed) return;

        const newTodo: Todo = {
            id: Date.now(),
            title: trimmed,
            completed: false
        };

        setTodos(prev => [...prev, newTodo]);
        setTitle("");
    };

    const toggleTodo = (id: number) => {
        setTodos(prev =>
            prev.map(todo =>
                todo.id === id
                    ? { ...todo, completed: !todo.completed }
                    : todo
            )
        );
    };

    const deleteTodo = (id: number) => {
        setTodos(prev => prev.filter(todo => todo.id !== id));
    };

    return (
        <div>
            <form onSubmit={addTodo}>
                <input
                    value={title}
                    onChange={e => setTitle(e.target.value)}
                    placeholder="Add a todo..."
                />
                <button type="submit">Add Todo</button>
            </form>

            {todos.length === 0 && <p>No todos yet</p>}

            {todos.map(todo => (
                <div key={todo.id}>
                    <input
                        type="checkbox"
                        checked={todo.completed}
                        onChange={() => toggleTodo(todo.id)}
                    />
                    <span
                        style={{
                            textDecoration: todo.completed
                                ? "line-through"
                                : "none"
                        }}
                    >
                        {todo.title}
                    </span>

                    <button onClick={() => deleteTodo(todo.id)}>
                        Delete
                    </button>
                </div>
            ))}
        </div>
    );
}

export default TodoApp;
Kya badla:
Change	Kyun
[...prev, newTodo]	Naya array banta hai, push ki jagah
map + { ...todo, completed: !todo.completed }	Sirf ek todo ki nayi copy, baaki same
setTodos(prev => prev.filter(...))	Filter ka result state mein jata hai
title.trim() + early return	Empty/whitespace todo block
Functional updates (prev =>)	Rapid clicks pe bhi latest state se kaam
<form onSubmit>	Enter key support, e.preventDefault() page reload rokta hai
State ko directly mutate kyun nahi karna chahiye?
1. React change detect nahi kar paata. React reference comparison (Object.is) karta hai, deep comparison nahi (wo bahut costly hoti). Same reference matlab "no change", to re-render skip.
2. Unpredictable bugs. Mutation se purani render ka data bhi chupchap badal jata hai. Closures, effects aur event handlers jo purani state pakde hain, unko inconsistent data milta hai.
3. Optimizations toot jati hain. React.memo, useMemo, useEffect dependencies, sab reference comparison pe chalte hain. Mutation karoge to ye ya to update nahi honge ya galat honge.
4. Strict Mode / Concurrent rendering. React kabhi-kabhi render ko do baar chalata hai ya rok kar dobara shuru karta hai. Mutation karne se side effects double ho sakte hain.
5. Debugging aur undo/redo mushkil. Immutable updates mein har state ki alag snapshot hoti hai, to time-travel debugging aur history easily possible hai.
Raj, Day 9 ka final challenge successfully complete! Tumne saare major bugs identify kiye aur corrected component bhi sahi direction mein likha hai. 🔥
Code Review
Tumhare 5 main bugs ke explanations correct hain:
Bug	Review
State mutation using push()	✅ Correct
Object mutation in toggleTodo()	✅ Correct
Ignoring filter() result	✅ Correct
Empty title validation	✅ Correct
Stale state / functional updates	✅ Correct
3 Important Improvements
1. React.FormEvent ka import

Agar tumhara project React types ko globally expose nahi karta, toh type ko explicitly import kar sakte ho:
import { useState } from "react";
import type { FormEvent } from "react";

const addTodo = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();
};
2. Date.now() se duplicate IDs

Bahut quickly multiple todos add hone par same millisecond mein duplicate IDs generate ho sakti hain.

Modern browsers mein crypto.randomUUID() use kar sakte ho:
interface Todo {
    id: string;
    title: string;
    completed: boolean;
}

const newTodo: Todo = {
    id: crypto.randomUUID(),
    title: trimmed,
    completed: false
};
3. Delete button ka type

Form ke andar buttons ka default type submit hota hai. Future mein delete button form ke andar ho, toh:
<button type="button" onClick={() => deleteTodo(todo.id)}>
    Delete
</button>
Tumhare current component mein delete button form ke bahar hai, isliye abhi issue nahi hai.
State Mutation: Ek important clarification
Tumne Object.is() correctly explain kiya.

Ek subtle point: setTitle("") bhi re-render trigger kar sakta hai, isliye mutated todos kabhi-kabhi UI mein dikh sakte hain. Lekin iska matlab ye nahi ki mutation sahi hai. React state ko immutable rakhna hi reliable approach hai.
📅 Day 9 Completed!
Aaj tumne practice ki:
- React state mutation
- Immutable updates
- useState<T[]>
- Functional state updates
- TypeScript event types
- Form handling
- Derived state
- API fetching and validation
- React rendering behavioru8888888888888