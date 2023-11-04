# 📜 Arcane Archives 📜
Welcome, intrepid mages, to the Arcane Archives! Herein lie the ancient scripts and incantations needed to summon and manage your mystical projects within the realm of Basecamp. Follow these inscriptions closely to master the art of project conjuration.

## 🧙‍♂️ Summoning the Projects 🧙‍♂️
To call forth your projects from the aether, you must perform the sacred rites as follows:

```python
# Replace 'your_ancient_token' with your actual Basecamp access token
from basecampwizardry import BasecampWizardry

# Initialize with your Basecamp access token
basecamp = BasecampWizardry(token="your_ancient_token")

# Conjure all projects
mystic_projects = basecamp.invoke_projects()
for project in mystic_projects:
    print(f"🔮 Project Title: {project.title}")
```
Each project you summon will be listed with its title and essence, ready for you to command.

## 🌱 Planting a Thought (Creating a Todo) 🌱
To plant the seed of a new task and watch it grow into fruition, chant the following:

```# Replace 'todo_list_id' with the id of the to-do list you wish to add to
todo_item = basecamp.create_todo(todo_list_id=12345, content="Conquer the arcane bugs")
print(f"🌿 New Task: {todo_item.content}")
```
This will add a new to-do item to your list, setting the stage for future accomplishments.

## 🔮 Gazing into the Future (Fetching Upcoming Events) 🔮
To peer into the mists of time and discern upcoming events, use this foresight charm:

```# Replace 'project_id' with the id of the project whose future you wish to see
upcoming_events = basecamp.get_project_events(project_id=12345)
for event in upcoming_events:
    print(f"🔮 Event: {event.title}")
    print(f"📅 Date: {event.date}")
```
This will reveal the scheduled events and deadlines, allowing you to prepare and plan accordingly.

## 🌟 Project Details Enchantment 🌟
To delve deeper into the secrets of a project, cast the following spell:

```# Replace 'project_id' with the id of the project you wish to inspect
detailed_project = basecamp.get_project_details(project_id=12345)
print(f"📖 Title: {detailed_project.title}")
print(f"🗓️ Last Updated: {detailed_project.last_updated}")
print(f"👥 Participants: {', '.join(participant.name for participant in detailed_project.participants)}")
```
This incantation will reveal the hidden details of your project, from the last update to the list of participants woven into its fabric.

## 🗺️ Navigating the Project Realms 🗺️
Should you wish to navigate through the various realms (sections) of your project, the following charm will guide your path:

```# Replace 'project_id' with the id of the project you wish to explore
sections = basecamp.get_project_sections(project_id=12345)
for section in sections:
    print(f"🌈 Section Name: {section.name}")
    print(f"📚 Description: {section.description}")
```
With this knowledge, you can traverse the project realms and uncover the tasks and discussions held within each section.

## 📅 Timely Divinations 📅
To foresee the events and deadlines that lie on the horizon, consult the Scroll of Time:

```# Replace 'project_id' with the id of the project whose future you wish to see
upcoming_events = basecamp.get_project_events(project_id=12345)
for event in upcoming_events:
    print(f"🕰️ Event: {event.title}")
    print(f"📆 Date: {event.date}")
```
This will allow you to prepare and plan for the future, ensuring that no deadline is missed and no meeting is forgotten.

May the wisdom contained within these Arcane Archives empower you to wield your projects with skill and finesse. Proceed with caution, for with great power comes great responsibility. 🪄✨