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
- [Hotkeys / Горячие клавиши](#hotkeys--горячие-клавиши)
- [Flags / Флаги](#flags--флаги)
- [License / Лицензия](#license--лицензия)

---

## Loader / Загрузка

```lua
local url = "https://raw.githubusercontent.com/Sasha2611Killer/ui-librarys/refs/heads/main/wally%20v2"
local library = loadstring(game:HttpGet(url))()

if type(library) ~= "table" then
    warn("[Wally v2] Library failed to load / Библиотека не загрузилась")
    return
end
```

---

## Window / Окно

```lua
-- underlinecolor = "rainbow" for rainbow / для радуги
local Window = library:CreateWindow("My Script", {})
```

---

## Section / Секция

```lua
Window:Section("Main") -- section header / заголовок секции
```

---

## Toggle / Переключатель

```lua
local MyToggle = Window:Toggle("Enable Feature", {
    default = false; -- default state / состояние по умолчанию
    flag    = "my_toggle"; -- flag name / имя флага
}, function(state)
    print("Toggle ->", state)
end)

-- MyToggle.Set(MyToggle, true) -- enable programmatically / включить программно
```

---

## Button / Кнопка

```lua
local MyButton = Window:Button("Click Me", function()
    print("Button pressed!")
end)

-- MyButton.Fire() -- press programmatically / нажать программно
```

---

## Text Box / Текстовое поле

```lua
Window:Box("Text Input", {
    type    = "text"; -- input type / тип ввода
    default = ""; -- default text / текст по умолчанию
    flag    = "my_text"; -- flag name / имя флага
}, function(value, old, focusLost)
    print("Text box ->", value)
end)
```

---

## Number Box / Числовое поле

```lua
Window:Box("Number Input", {
    type    = "number"; -- input type / тип ввода
    default = 5; -- default value / значение по умолчанию
    min     = 0; -- min value / минимум
    max     = 100; -- max value / максимум
    flag    = "my_number"; -- flag name / имя флага
}, function(value)
    print("Number box ->", value)
end)
```

---

## Keybind / Привязка клавиши

```lua
Window:Bind("Toggle Key", {
    default = Enum.KeyCode.F; -- default key / клавиша по умолчанию
    kbonly  = true; -- keyboard only / только клавиатура
    flag    = "my_bind"; -- flag name / имя флага
}, function()
    print("Bind pressed!")
end)
```

---

## Slider / Ползунок

```lua
local MySlider = Window:Slider("WalkSpeed", {
    default = 16; -- default value / значение по умолчанию
    min     = 1; -- min value / минимум
    max     = 100; -- max value / максимум
    precise = false; -- true = decimals / true = десятичные значения
    flag    = "my_slider"; -- flag name / имя флага
}, function(value)
    print("Slider ->", value)
end)

-- MySlider.Set(MySlider, 50) -- set value programmatically / выставить значение программно
```

---

## Dropdown / Выпадающий список

```lua
local MyDropdown = Window:Dropdown("Select Option", {
    list = {"Option A", "Option B", "Option C"}; -- list items / элементы списка
    flag = "my_dropdown"; -- flag name / имя флага
}, function(value)
    print("Dropdown ->", value)
end)

-- MyDropdown.Refresh(MyDropdown, {"New 1", "New 2"}) -- refresh list / обновить список
```

---

## Search Box / Поиск

```lua
local reloadSearch, searchBox = Window:SearchBox("Search items...", {
    list = {"Apple", "Banana", "Cherry", "Date", "Elderberry"}; -- search list / список для поиска
    flag = "my_search"; -- flag name / имя флага
}, function(value)
    print("Search selected ->", value)
end)

-- reloadSearch({"New A", "New B", "New C"}) -- refresh search list / обновить список поиска
```

---

## Hotkeys / Горячие клавиши

| Key / Клавиша | Action / Действие |
|---|---|
| `RightControl` | Toggle all windows / Показать-скрыть все окна |
| `F` | Example bind / Пример привязки (`Window:Bind`) |

---

## Flags / Флаги

Every control with a `flag` option writes its value to `Window.flags.<flag>`.  
Каждый контрол с опцией `flag` записывает значение в `Window.flags.<flag>`.

```lua
Window.flags.my_toggle     -- boolean
Window.flags.my_text       -- string
Window.flags.my_number     -- number
Window.flags.my_slider     -- number
Window.flags.my_dropdown   -- string
Window.flags.my_search     -- string
Window.flags.my_bind       -- Enum.KeyCode / UserInputType
```

---

## License / Лицензия

MIT — free to use, modify and share.  
MIT — свободно использовать, изменять и распространять.
