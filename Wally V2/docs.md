# Wally v2 — UI Template

> Lightweight Roblox UI library template.  
> Лёгкий шаблон UI-библиотеки для Roblox.

---

## Table of Contents / Содержание

- [Quick Start / Быстрый старт](#quick-start--быстрый-старт)
- [Full Template / Полный шаблон](#full-template--полный-шаблон)
- [Components / Компоненты](#components--компоненты)
- [Programmatic Control / Управление из кода](#programmatic-control--управление-из-кода)
- [Flags / Флаги](#flags--флаги)
- [Notes / Примечания](#notes--примечания)
- [License / Лицензия](#license--лицензия)

---

## Quick Start / Быстрый старт

```lua
local url = "https://raw.githubusercontent.com/Sasha2611Killer/ui-librarys/refs/heads/main/wally%20v2"
local library = loadstring(game:HttpGet(url))()

if type(library) ~= "table" then
    warn("[Wally v2] Library failed to load / Библиотека не загрузилась")
    return
end

local Window = library:CreateWindow("My Script", {})
