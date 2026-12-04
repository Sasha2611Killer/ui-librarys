# Wally v2 — UI Template

> Lightweight Roblox UI library template.  
> Лёгкий шаблон UI-библиотеки для Roblox.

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
