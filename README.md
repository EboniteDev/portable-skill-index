# LLM Skills Index

A personal collection of reusable instruction files for LLMs.
Each skill is a standalone Markdown file hosted either on github, your server or any other cloud platform that can have .md files uploaded. This repository is the index, for keeping all your skills in one place.
## Usage

Copy the prompt below, replace the placeholders, and paste it as the first message in a new chat.

~~~
Open SKILL_URL and apply only its rules to this conversation.
Respond in REPLY_LANGUAGE.
If you cannot open the link, say so.
~~~
#### Or to use multiple skills
Upload the index to the conversation and copy this prompt:
~~~
In the skill index that I upload read the skills numbered [1,2,3…] and apply their rules to this conversation.
Respond in REPLY_LANGUAGE.
If you cannot open the links, say so.
~~~
## Add a skill

Simply edit the table and add a number, name and the URL of the skill you desire to use.
## Best Practices

- Keep each description short and focused since it’s only for you to use.
- The skill language and the output language are separate, most skills will be written in English.
- If a model cannot open links, paste the skill text instead.