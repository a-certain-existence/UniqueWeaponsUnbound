# Russian — Unique Weapons Unbound glossary

Grounded in PR #6's native review (the one genuine native review this
language has had in the family) plus this repo's own machine-assisted
generation. Family-shared mechanics (`LanguageWorker` behavior, style/corpus
rules, vanilla-grounded common vocabulary, including the general
Cancel-button and job-report-register findings PR #6 also produced) live in
the `l10n/` submodule at `l10n/languages/Russian.md` — this file holds only
what is specific to Unique Weapons Unbound.

Russian arrived as a one-time community contribution (PR #6) and is
maintained here like every other language since: use your own judgement on
phrasing, grounded in vanilla as usual. The contributor accepted several of
our corrections at the time, and no further contributions are expected.

## Weapon-trait word check (mandatory per repo — see SKILL.md)

| English | Use | Never | Why |
|---|---|---|---|
| trait (weapon) | свойство | черта | Odyssey `WeaponTraits`=Свойства. черта is both the pawn-personality word AND Royalty's official *persona*-weapon word (`Stat_Thing_PersonaWeaponTrait_Label`=Черты — PersonaWeaponsUnbound's domain, discovered there 2026-07): the DLC domains diverge in RU, so this row is Odyssey-scoped, not a general "never черта for weapons" |

## UWU domain vocabulary

| English | Use | Never | Why |
|---|---|---|---|
| ideoligion | идеолигия | идеология | vanilla's coined portmanteau (`ReformIdeoligion`) |
| charge (weapons) | энерг- root | заряд- | vanilla `Gun_ChargeRifle`=энерговинтовка; заряд reads as ammo |
| fueled/electric smithy | топливная кузня / электрокузня | кузница | vanilla building labels |
| machining table | верстак | обрабатывающий стол | vanilla building label |
| fabrication bench | высокоточный станок | сборочный стол | vanilla building label |

Add rows here whenever a native review lands corrections.

## Weapon and trait labels in case slots (2026-12-16, ported from the Persona Weapons Unbound review)

A weapon or trait label arrives in the nominative and Russian needs another
case in almost every slot, so `Настройка {0} прервана` rendered as
"Настройка импульсная винтовка прервана". Every such string puts a
declinable head noun in front and quotes the label: `Настройка оружия «{0}»
прервана`, `добавляет свойство «{0}» оружию «{1}»`, `Конфликтует со
свойством «{0}»`, `Оружие «{0}» настроено`, `требуется качество «{0}» или
выше`. `{lookup: {0}; Case; 1}` is not used on purpose: a named weapon or a
modded label misses `Case.txt`, and a miss comes back lowercased.

From the same port: `изготовление` for crafting in every in-game string
(vanilla ru has no `крафт`. The Workshop page keeps the slang because it has
no bytes to spare), `ультратехнологичный` as Core `TechLevel_Ultra` spells
it, `идеолигия` for the ideoligion colour and relic lines, `Соблюдать
правило единственного свойства` for the lone trait setting, and the skill
check radio group headed `Кто должен обладать навыком` so its options stay
nominative.
