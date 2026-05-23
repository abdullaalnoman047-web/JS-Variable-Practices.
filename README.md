I've learning JS for last 40 days and I solved problems regularly but it's my first upload.
list of problems i sloved that i uploaded:-
User profile manager[Build a simple user profile system. Declare a user object with name, age, email, isLoggedIn. Write functions to: update the email, toggle login status, and display a profile summary string.
STARTER CODE
Copy
// starter code
const user = {
  name: "How",
  age: 22,
  email: "how@example.com",
  isLoggedIn: false
};

// TODO: function updateEmail(newEmail) { ... }
// TODO: function toggleLogin() { ... }
// TODO: function getProfileSummary() { ... }]

Config manager:-
[Simulate a real app config system. Use const for settings that never change (API_URL, MAX_RETRIES). Use let for runtime state (currentTheme, isDebugMode). Add a function that resets runtime state to defaults.

STARTER CODE
Copy
// starter code
const CONFIG = {
  API_URL: "https://api.example.com",
  MAX_RETRIES: 3,
  APP_NAME: "ConvertLab"
};

let runtimeState = {
  // TODO: fill in
};

// TODO: function resetState() { ... }]

type safe calculator:-
Build a calculator that takes two inputs. Before calculating, validate that both are actual numbers (not NaN, not strings). If invalid, return a descriptive error message instead of crashing.

STARTER CODE
Copy
// starter code
function calculate(a, b, operation) {
  // TODO: validate types first
  // TODO: handle +, -, *, /
  // TODO: handle division by zero
}

console.log(calculate(10, 5, "+"));    // 15
console.log(calculate("hi", 5, "+"));  // Error: ...
console.log(calculate(10, 0, "/"));    // Error: ...




From Input sanitizer:-
[Given raw form inputs (name, age, email as strings), write a sanitizer that: trims whitespace, converts age to a real number, lowercases email, and flags missing/empty fields with a proper message.

STARTER CODE
Copy
// starter code — inputs come as strings from a form
const rawInput = {
  name: "  How  ",
  age: "22",
  email: "  HOW@GMAIL.COM",
  phone: ""
};

// TODO: function sanitize(input) { ... }
// Should return a clean object + a warnings array]

Dark mode toggle state:-
Simulate a theme preference system. Store the theme in a variable. Write toggle and set functions. Use localStorage-like object (plain JS object) to 'persist' the preference. On load, read from storage or default to 'light'.

STARTER CODE
Copy
// starter code
const storage = {}; // pretend this is localStorage

// TODO: function loadTheme() — read from storage or default 'light'
// TODO: function setTheme(theme) — save to storage
// TODO: function toggleTheme() — flip between light/dark

let currentTheme = loadTheme();
console.log(currentTheme); // 'light'
toggleTheme();
console.log(currentTheme); // 'dark'











