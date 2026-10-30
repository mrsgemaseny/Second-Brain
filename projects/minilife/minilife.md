# MiniLife (USSR: Untitled Sandbox Survival RPG)

**Репо:** [github.com/mrsgemaseny/MiniLife](https://github.com/mrsgemaseny/MiniLife)  
**Локальный путь:** `c:/Users/murat/IdeaProjects/new_world/MiniLife`  
**Мастер Спецификация:** `MiniLife/PROJECT_MiniLife.md`  
**Engine:** Godot 4.x | **Язык:** GDScript (строгая типизация) | **Вид:** 2D Изометрия | **Режим:** Соло PC  
**Статус:** **Level 1 — Prototype / Active M1 (World, Fog, Character)**  

---

## Концепция
Kenshi meets RimWorld meets Minecraft — открытый изометрический мир выживания с процедурными событиями, добычей ресурсов, строительством базы и живым социальным симом.

## Ключевые Архитектурные Принципы
1. **Signal Bus Isolation**: Все системы (`WorldSystem`, `CombatSystem`, `CraftSystem`, `BuildingSystem`, `EventSystem`, `FactionSystem`, `QuestSystem`, `SaveSystem`) общаются исключительно через `SignalBus` (`autoloads/signal_bus.gd`). Прямые кросс-системные вызовы запрещены.
2. **Isometric YSort с первого дня**: `y_sort_enabled = true` настраивается на всех слоях сущностей и структур с первого дня во избежание переделки сцен.
3. **Delta-Save Чанков (16x16)**: Мир делится на чанки 16х16 тайлов. Сохраняются исключительно изменения (дельты) от procedural seed в `saves/<world>/chunks/<x>_<y>.json`. Немодифицированные чанки файлов не создают.
4. **Simulation Bubble (3-Tier LOD)**:
   - `< 50` тайлов: полный расчет каждый кадр.
   - `50–100` тайлов: тик раз в 5 секунд.
   - `> 100` тайлов: тик раз в 30 секунд.
5. **Fog of War Кеширование**: 3 состояния (`UNEXPLORED`, `VISITED`, `VISIBLE`). Пересчет видимости только при смене тайла игроком.
6. **Permadeath & Persistent Achievements**: Пермасмерть при голоде=0 или HP=0 стирает слот мира, но `saves/achievements.json` персистентен между смертями.

---

## Roadmap Майлстоуны
- **M1 (Мир, туман, персонаж)**: Изометрический TileMap + YSort, 2 биома (равнина, лес), туман войны (3 состояния), чанки 16x16, движение, голод, статы, навыки добычи, инвентарь, автосейв 5м.
- **M2 (Крафт, строительство, прогрессия)**: CraftSystem, BuildingSystem (snap-to-grid), классы, трейты, HUD.
- **M3 (Бой, враги, POI)**: CombatSystem (melee/ranged, knockback, статусы), AI врагов, генерация POI.
- **M4 (NPC, фракции, квесты, события)**: FactionSystem, симуляция NPC LOD, диалоги, квесты с таймерами, события.
- **M5 (Финал, полировка, контент)**: Финальный босс, цепочки фракций, оставшиеся биомы, звук, балансировка.

---

## 🔗 Связи в Базе Знаний
- **Мастер Спека:** `MiniLife/PROJECT_MiniLife.md`
- **Журнал разработки:** `Brain's protocol - second brain/journal/YYYY-MM-DD/minilife.md`
- **Глобальный контекст:** [[context/projects|Реестр проектов]], [[context/me|Досье]]
