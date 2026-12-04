# Wally v2 — UI Template

> Lightweight Roblox UI library template.  
> Лёгкий шаблон UI-библиотеки для Roblox.

---

## Table of Contents / Содержание

- [Source / Сурс](source.lua)
- [Loader / Загрузка](#loader--загрузка)
- [Window / Окно](#window--окно)
- [Section / Секция](#section--секция)
- [Toggle / Переключатель](#toggle--переключатель)
- [Button / Кнопка](#button--кнопка)
- [Text Box / Текстовое поле](#text-box--текстовое-поле)
- [Number Box / Числовое поле](#number-box--числовое-поле)
- [Keybind / Привязка клавиши](#keybind--привязка-клавиши)
- [Slider / Ползунок](#slider--ползунок)
- [Dropdown / Выпадающий список](#dropdown--выпадающий-список)
- [Search Box / Поиск](#search-box--поиск)

---

## Loader / Загрузка

```lua
local url = "https://raw.githubusercontent.com/Sasha2611Killer/ui-librarys/refs/heads/main/wally%20v2"
local library = loadstring(game:HttpGet(url))()

if type(library) ~= "table" then
    warn("[Wally v2] Library failed to load / Библиотека не загрузилась")
    return
end
