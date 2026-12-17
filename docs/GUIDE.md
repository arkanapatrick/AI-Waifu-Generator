# AI Waifu Generator

Create an anime girlfriend who talks back, remembers you and sends pictures. Husbandos too. Adults only.

> **What this is:** a guide to building your own AI waifu on [Joi AI](https://dchai.in/g/github.com/ss), a browser platform for 18+ AI companions.
> **What this is not:** an anime streaming site, a streaming API or a scraper. No anime episodes are hosted here; the only code is a small prompt builder that prints text. Last checked: December 2026.

## Prompt builder

`prompt_builder.py` in the repository root prints ready-made requests from `prompts.json`. It needs Python 3.8 or newer and nothing else.

```text
python prompt_builder.py -n 3
python prompt_builder.py --list
python prompt_builder.py --set outfit="black evening dress"
```

Every request describes an adult character (25+), and that part cannot be changed with `--set`.

## A waifu that answers

Watching anime, your favourite character never talks to you. An AI waifu does: you design her, she chats in character, remembers what you told her and sends pictures when you ask.

| | What you get |
| --- | --- |
| Look | Anime or realistic style; hair, eyes, body, outfit |
| Personality | Any archetype you describe, from tsundere to onee-san |
| Chat | Text chat and roleplay that remembers your preferences; 18+ chat on Premium |
| Pictures | Ask in the chat; same character every time |
| Videos | Short videos in the same chat |
| Husbandos | Male characters through the Guys filter, or the creator |

## Make her in four steps

1. [Open Joi AI](https://dchai.in/g/github.com/ss) and sign up (18+).
2. Go to **Create AI**, choose the **anime** style and her look.
3. Write her personality with the [archetype cheat sheet](#archetype-cheat-sheet).
4. Say hi. When the mood is right, ask her for a picture.

Not in the mood to build one? Open the **Anime** category in the catalog and start chatting with a ready-made character.

## Archetype cheat sheet

Paste one of these into the personality field and adjust it. Every character is an adult; put her age (25 or older) in the description.

| Archetype | Personality text to start from |
| --- | --- |
| Tsundere | Sharp-tongued and proud, pretends not to care, softens when you are kind to her. |
| Kuudere | Calm and quiet, dry humour, shows affection through small gestures. |
| Dandere | Shy at first, opens up and gets playful once she trusts you. |
| Onee-san | Confident, teasing older woman who likes to take the lead. |
| Genki | Energetic, loud, always planning the next adventure. |
| Yandere (soft) | Devoted and a little jealous, in a playful way. |

## Conversation starters

| You want | Say |
| --- | --- |
| Break the ice | "Tell me about your day. What annoyed you most?" |
| Roleplay | "We're stuck in a fantasy inn during a storm. Start the scene." |
| A picture | "Send me a selfie, anime style, in your favourite hoodie, cozy room at night." |
| A new look | "Same you, but in a black evening dress at a rooftop bar." |
| Memory check | "What do you remember about me so far?" |

<div align="center">

**[Meet your waifu →](https://dchai.in/g/github.com/ss)**

</div>

## For developers

This repository has no API. Its only code is `prompt_builder.py`, which prints selfie requests, personalities and conversation starters from `prompts.json`. If you want to build a waifu yourself, the open-source route is:

- [SillyTavern](https://github.com/SillyTavern/SillyTavern): chat front end with character cards and lorebooks.
- [KoboldCpp](https://github.com/LostRuins/koboldcpp) or [Ollama](https://github.com/ollama/ollama): run a local language model as the backend.
- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) with an anime checkpoint such as [Animagine XL 4.0](https://huggingface.co/cagliostrolab/animagine-xl-4.0) for pictures.

Expect an evening of setup and a GPU for the pictures. The hosted route above has chat, memory, pictures and videos ready out of the box.

## Cost

Free account with limits; Premium about $13.99 for 1 month, $20.99 for 3 months or $47.99 for 12 months (third-party reviews, December 2026). Premium includes your own characters, unlimited premium chat with 18+ conversations, and roughly 1,000 to 1,500 Neurons a month for pictures and videos. Extra Neuron packs start at about $9.99 for 500.

## FAQ

<details>
<summary><b>Can I watch anime here?</b></summary>

No. This is not a streaming site and has no episodes or links to them. Use licensed streaming services for anime.
</details>

<details>
<summary><b>Can my waifu be a character from an existing anime?</b></summary>

Create an original character. Existing characters belong to their studios, and many are underage, which is never allowed for adult content.
</details>

<details>
<summary><b>Does it work on a phone?</b></summary>

Yes, in the mobile browser. Nothing to install.
</details>

## Adults only

- 18+ only, and only where adult content is legal for you.
- Characters must be adults: no school settings, school uniforms or childlike looks.
- No content of real, identifiable people without their consent.

## Disclosure

Independent guide, not an official Joi AI repository, and not affiliated with any anime streaming site. Joi AI links here are affiliate links: the author may earn a commission if you subscribe through them, at no extra cost to you.
