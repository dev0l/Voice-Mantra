mkdir voice-mantra
cd voice-mantra

# Core folders
mkdir design notes trello ios server web

# Create file placeholders or copy your existing md files
touch README.md
touch design/product-requirements.md
touch notes/scrum-lightweight.md
touch notes/agile-manifesto.md
touch notes/meeting-logs.md
touch trello/board-structure.txt

# Server mock
mkdir -p server/src
echo "console.log('mock api');" > server/src/index.js

# Web placeholder
mkdir -p web/src
echo "export default function App(){ return null }" > web/src/App.tsx
