# Psygon: game design

The rules of the game. `core/` is built from this file, so anything not written here isn't a rule
yet. João has the final word on design.

## What we know

- Slay the Spire-style roguelite deck builder, fought in turns. No walking.
- The player is a little dragon who is a psychologist, fighting inside patients' minds. Each patient
  is one of psychology's main problems.
- You only get the **top card** of your deck, and do one of three things with it:
  - **Play**: use it on the enemy.
  - **Hold**: keep it for a later turn.
  - **Give**: hand it to the enemy, which uses it on you straight away.
- **Mana** is a resource to manage. Reaching 0 mana heals you and gives a point that makes you
  stronger.
- Goal: a demo first, then Steam.

## Open questions

Felipe answers what he can first; the rest gets settled with João. Write each answer next to
`Felipe:` / `João:`, and the agreed rule next to `Decided:`. Once a section is decided, it gets
rewritten as rules above and its questions are removed.

### Turn and top card

1. Do I only see the top card, or also the next one (or more, with some card or power)?
   - Felipe:
   - João:
   - Decided:
2. How many cards per turn? Does a turn end when I choose, when mana runs out, or after one card?
   - Felipe:
   - João:
   - Decided:
3. Is there anything like a hand at all, or are the held cards my hand?
   - Felipe:
   - João:
   - Decided:

### Hold

4. How many cards can I hold? Can that grow?
   - Felipe:
   - João:
   - Decided:
5. Does holding cost mana? Does using a held card?
   - Felipe:
   - João:
   - Decided:
6. Do held cards stay forever, or expire / get discarded at the end of a turn or a fight?
   - Felipe:
   - João:
   - Decided:
7. Can I give a held card to the enemy later?
   - Felipe:
   - João:
   - Decided:

### Give

8. When I give a card, does it hit me at full strength, changed, or weaker?
   - Felipe:
   - João:
   - Decided:
9. Is giving free? Does it give me anything back (mana, a draw, a buff)?
   - Felipe:
   - João:
   - Decided:
10. Why would I give a card? Bad cards in my deck (curses, the patient's "thoughts") I want gone?
    - Felipe:
    - João:
    - Decided:
11. Where does a given card go after: back to my deck, discarded, gone for good?
    - Felipe:
    - João:
    - Decided:

### Mana and the 0-mana rule

12. How much mana per turn? Does it reset each turn or carry over?
    - Felipe:
    - João:
    - Decided:
13. How do I lose mana: card costs only, or enemies drain it too?
    - Felipe:
    - João:
    - Decided:
14. Reaching 0: how much do I heal? Once per turn, per fight, or every time?
    - Felipe:
    - João:
    - Decided:
15. The empower point: what does it buy, and when do I spend it (right away, between fights)?
    - Felipe:
    - João:
    - Decided:
16. Can I spend more than I have? Is there a downside to hitting 0, so it's a real choice?
    - Felipe:
    - João:
    - Decided:

### Deck

17. After a card is played: discard pile, reshuffled when the deck is empty? Cards used up for good
    (exhaust)?
    - Felipe:
    - João:
    - Decided:
18. Starting deck: how many cards, which ones?
    - Felipe:
    - João:
    - Decided:
19. Between fights: add a card (pick 1 of 3?), remove one, upgrade one? Rarities?
    - Felipe:
    - João:
    - Decided:

### Enemies and patients

20. Does the enemy show what it'll do next turn (intent)?
    - Felipe:
    - João:
    - Decided:
21. Is one patient one fight, or several fights inside one mind ending in a boss?
    - Felipe:
    - João:
    - Decided:
22. How does each psychological problem change the fight (its own mechanic, like anxiety draining
    mana)? Which problems for the demo?
    - Felipe:
    - João:
    - Decided:
23. Statuses (poison, weak…) and passive items like Slay the Spire's relics: yes or no?
    - Felipe:
    - João:
    - Decided:

### Run and progression

24. A run: one patient, or several patients in a row with a map and choices between them?
    - Felipe:
    - João:
    - Decided:
25. What happens between fights: rest, shop, events? What's the Desk for?
    - Felipe:
    - João:
    - Decided:
26. Anything kept between runs (unlocks, new cards, story), or every run from zero?
    - Felipe:
    - João:
    - Decided:

### Story, art, demo

27. How is the story told: dialogue, notes on the desk, between patients?
    - Felipe:
    - João:
    - Decided:
28. Art style: pixel art or painted? Which screen size does João draw for? (decides scaling)
    - Felipe:
    - João:
    - Decided:
29. The demo: how many patients, cards and enemies?
    - Felipe:
    - João:
    - Decided:
30. Mouse only, or also controller (Steam Deck)?
    - Felipe:
    - João:
    - Decided:
