import os

base = "/mnt/data/iOS_Development"
os.makedirs(base, exist_ok=True)
design = os.path.join(base, "design")
trello = os.path.join(base, "trello")
notes = os.path.join(base, "notes")

for d in [design, trello, notes]:
    os.makedirs(d, exist_ok=True)

# Board structure
board_txt = """Trello Board Structure

Lists:
- Backlog
- Ready
- In Progress
- Review
- Done
- Notes

Core Cards:
1. Repo skeleton + README
2. Create List Flow
3. List Detail Screen
4. Create Affirmation Title
5. Affirmation Editor

Notes Cards:
- Scrum Lightweight Version
- Agile Manifesto
"""

with open(os.path.join(trello, "board-structure.txt"), "w") as f:
    f.write(board_txt)

# Scrum lightweight md
scrum_md = """# Scrum – Our Light-Weight Version

## Sprint Rhythm
- Work in short cycles (~1 week)
- Start with a quick Planning
- End with a short Review / Retrospective

## Daily Scrum (optional)
- What did I finish yesterday?
- What will I do today?
- What might block me?

## Roles
- Product / Vision: structure, docs, priorities
- Dev: build UI, implement tasks

## Board Flow
Backlog → Ready → In Progress → Review → Done

## Principle
Presence before speed.
"""

with open(os.path.join(notes, "scrum-lightweight.md"), "w") as f:
    f.write(scrum_md)

# Agile manifesto md
agile_md = """# Agile Values & Mindset (The Agile Manifesto)

## The Four Values
1. Individuals and interactions over processes and tools  
2. Working software over comprehensive documentation  
3. Customer collaboration over contract negotiation  
4. Responding to change over following a plan  

## Short Principles
- Deliver in small increments  
- Welcome changing requirements  
- Keep a sustainable pace  
- Close collaboration  
- Technical excellence  
- Simplicity  
- Regular reflection  

## Our Internal Version
Presence before speed.  
Clarity before coding.  
Conversation before assumption.  
Flow before force.  
"""

with open(os.path.join(notes, "agile-manifesto.md"), "w") as f:
    f.write(agile_md)

# Meeting logs template
meeting_logs = """# Meeting Logs

Use this file to note key decisions, insights, blockers, or reflections.

Template:
- Date:
- Who was present:
- What we discussed:
- Decisions made:
- Next steps:
"""

with open(os.path.join(notes, "meeting-logs.md"), "w") as f:
    f.write(meeting_logs)
