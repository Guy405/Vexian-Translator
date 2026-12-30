# Vexian-Translator
Vexian is a random new language I created

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VEXIAN | Language Translator</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  min-height: 100vh;
  padding: 25px;
  background: #080d16;
  color: #e8faff;
  font-family: Arial, sans-serif;
}

.container {
  max-width: 850px;
  margin: 35px auto;
}

header {
  text-align: center;
  margin-bottom: 30px;
}

h1 {
  color: #42eaff;
  letter-spacing: 7px;
  font-size: 38px;
  margin-bottom: 8px;
}

.subtitle { color: #8296a9; }

.panel {
  background: #111b2a;
  border: 1px solid #234052;
  border-radius: 14px;
  padding: 20px;
  margin-bottom: 18px;
}

.controls {
  display: flex;
  gap: 12px;
  align-items: center;
  margin-bottom: 15px;
}

select, button, input, textarea {
  background: #0a1421;
  color: #e8faff;
  border: 1px solid #31536a;
  border-radius: 8px;
  padding: 12px;
  font: inherit;
}

select { flex: 1; }

button {
  cursor: pointer;
  transition: 0.2s;
}

button:hover {
  border-color: #42eaff;
  color: #42eaff;
}

textarea {
  width: 100%;
  min-height: 135px;
  resize: vertical;
  line-height: 1.6;
}

.output {
  min-height: 100px;
  padding: 16px;
  background: #08111d;
  border: 1px solid #234052;
  border-radius: 8px;
  white-space: pre-wrap;
  overflow-wrap: anywhere;
  line-height: 1.7;
  font-size: 18px;
}

.section-title {
  color: #42eaff;
  margin-top: 0;
}

.dictionary-search {
  width: 100%;
  margin-bottom: 12px;
}

.dictionary-list {
  max-height: 250px;
  overflow-y: auto;
}

.entry {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  padding: 9px;
  border-bottom: 1px solid #203247;
}

.entry span:last-child {
  color: #42eaff;
  text-align: right;
}

.small {
  color: #8296a9;
  font-size: 12px;
}
</style>
</head>

<body>
<div class="container">

<header>
  <h1>VEXIAN</h1>
  <div class="subtitle">A Universal Language Translation System</div>
</header>

<div class="panel">
  <div class="controls">
    <select id="direction">
      <option value="en-vx">English → Vexian</option>
      <option value="vx-en">Vexian → English</option>
    </select>
    <button id="swap">⇄ Swap</button>
  </div>

  <h3 class="section-title">Input</h3>
  <textarea id="input" placeholder="Enter text to translate..."></textarea>

  <h3 class="section-title">Translation</h3>
  <div class="output" id="output">Your translation will appear here...</div>

  <div class="controls" style="margin-top:15px">
    <button id="copy">Copy translation</button>
    <button id="clear">Clear</button>
  </div>

  <div class="small">
    Unknown words are shown in brackets until they are added to the dictionary.
  </div>
</div>

<div class="panel">
  <h3 class="section-title">Vexian Dictionary</h3>
  <input class="dictionary-search" id="search"
    placeholder="Search the dictionary...">
  <div class="dictionary-list" id="dictionary"></div>
</div>

</div>

<script>
// ========================================
// VEXIAN DICTIONARY
// Add new vocabulary inside this object.
// ========================================

const words = {
  "hello": "Væx",
  "goodbye": "Nul'ka",
  "friend": "Zorath",
  "enemy": "Kha'ven",
  "thank": "Veyra",
  "what": "Threx",
  "danger": "Azh'kor",
  "home": "Mivak",
  "freedom": "Xælor",
  "strange": "Drovak",
  "this": "Vael'kor",
  "is": "Thessa",
  "computer": "Vekh'naer",
  "store": "Moruun",
  "the": "Aeth",
  "hell": "Draevor"
};

// ========================================
// TRANSLATION ENGINE
// ========================================

const input = document.getElementById("input");
const output = document.getElementById("output");
const direction = document.getElementById("direction");

function makeReverseDictionary() {
  const reverse = {};

  for (const [english, vexian] of Object.entries(words)) {
    reverse[vexian.toLowerCase()] = english;
  }

  return reverse;
}

function translate(text) {
  const reverse = makeReverseDictionary();
  const dictionary = direction.value === "en-vx"
    ? words
    : reverse;

  // Preserve punctuation, spaces, and line breaks.
  return text.replace(/[A-Za-zÀ-ÿÆæ'’-]+/g, token => {
    const translated = dictionary[token.toLowerCase()];

    if (!translated) return `[${token}]`;

    // Keep the original capitalization style.
    if (token === token.toUpperCase()) {
      return translated.toUpperCase();
    }

    if (token[0] === token[0].toUpperCase()) {
      return translated[0].toUpperCase() + translated.slice(1);
    }

    return translated;
  });
}

function updateTranslation() {
  const text = input.value;

  output.textContent = text
    ? translate(text)
    : "Your translation will appear here...";
}

// ========================================
// DICTIONARY DISPLAY
// ========================================

function displayDictionary(filter = "") {
  const list = document.getElementById("dictionary");
  list.innerHTML = "";

  const entries = Object.entries(words).filter(([english, vexian]) =>
    english.toLowerCase().includes(filter.toLowerCase()) ||
    vexian.toLowerCase().includes(filter.toLowerCase())
  );

  if (!entries.length) {
    list.textContent = "No matching words found.";
    return;
  }

  for (const [english, vexian] of entries) {
    const entry = document.createElement("div");
    entry.className = "entry";

    const left = document.createElement("span");
    left.textContent = english;

    const right = document.createElement("span");
    right.textContent = vexian;

    entry.append(left, right);
    list.appendChild(entry);
  }
}

// ========================================
// BUTTONS AND EVENTS
// ========================================

input.addEventListener("input", updateTranslation);
direction.addEventListener("change", updateTranslation);

document.getElementById("swap").addEventListener("click", () => {
  direction.value = direction.value === "en-vx" ? "vx-en" : "en-vx";
  updateTranslation();
});

document.getElementById("copy").addEventListener("click", async () => {
  if (!input.value || output.textContent === "Your translation will appear here...") {
    return;
  }

  try {
    await navigator.clipboard.writeText(output.textContent);
    document.getElementById("copy").textContent = "Copied!";
    setTimeout(() => {
      document.getElementById("copy").textContent = "Copy translation";
    }, 1500);
  } catch {
    alert("Copying wasn't available. Select the translation and copy it manually.");
  }
});

document.getElementById("clear").addEventListener("click", () => {
  input.value = "";
  updateTranslation();
});

document.getElementById("search").addEventListener("input", event => {
  displayDictionary(event.target.value);
});

// Start the translator.
displayDictionary();
</script>
</body>
</html>
