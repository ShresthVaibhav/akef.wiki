<h1 align="center">akef</h1>

<p align="center">
  Async Python wrapper for <b>Arknights: Endfield</b>. Your SKPORT account card, operators with gear, pull<br>
  history, endgame records, daily check-in and the wiki, plus Enka profiles and in-game final stats.
</p>

<p align="center">
  <a href="https://pypi.org/project/akef/"><img src="https://img.shields.io/pypi/v/akef?color=ffc800&labelColor=1a1c21" alt="PyPI"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-ffc800?labelColor=1a1c21" alt="Python 3.10+">
  <a href="https://github.com/ShresthVaibhav/akef/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-ffc800?labelColor=1a1c21" alt="MIT"></a>
  <a href="https://shresthvaibhav.github.io/akef/"><img src="https://img.shields.io/badge/docs-site-ffc800?labelColor=1a1c21" alt="Docs"></a>
</p>

---

```
pip install akef
```

```py
async with akef.Client("your account token") as client:
    card = await client.card()
    print(card.name, card.base.level)
    print(f"sanity {card.stamina.current}/{card.stamina.max}")
```

## 📚 This wiki

| Page | What's in it |
| --- | --- |
| 🚀 **[[Getting Started]]** | getting your token, first request, several accounts |
| 🎲 **[[Pull History]]** | pulls, pity, saving and topping up |
| 📅 **[[Daily Check-in]]** | the calendar and claiming every day |
| 🧮 **[[Enka and Final Stats]]** | profiles by UID, stats like the in-game screen |
| 🤖 **[[Bot Recipes]]** | using it in discord.py / Telegram bots |
| ⚡ **[[Caching and Logins]]** | what's cached, `login_file`, expired logins |
| ❓ **[[FAQ]]** | the usual problems |

Every method is on the **[docs site](https://shresthvaibhav.github.io/akef/)**, a script for every feature is in
**[examples](https://github.com/ShresthVaibhav/akef/tree/main/examples)**.

## 🃏 Made with akef

[akef-cards](https://github.com/ShresthVaibhav/akef-cards) turns akef's data into image cards.

<p align="center">
  <a href="https://github.com/ShresthVaibhav/akef-cards"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/operator_2.jpg" width="760" alt="akef-cards operator card"></a>
</p>
