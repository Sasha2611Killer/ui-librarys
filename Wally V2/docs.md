# Wally v2 — UI Template

> Lightweight Roblox UI library template.  
> Лёгкий шаблон UI-библиотеки для Roblox.

---

## Table of Contents / Содержание

- [Full Template / Полный шаблон](#full-template--полный-шаблон)
- [Components / Компоненты](#components--компоненты)
- [Programmatic Control / Управление из кода](#programmatic-control--управление-из-кода)
- [Flags / Флаги](#flags--флаги)
- [Hotkeys / Горячие клавиши](#hotkeys--горячие-клавиши)
- [Notes / Примечания](#notes--примечания)
- [License / Лицензия](#license--лицензия)

---

## Full Template / Полный шаблон

```lua
--[[
    Wally v2 — UI Template
    Toggle all windows: RightControl / Показать-скрыть окна: RightControl
    Read flags: Window.flags.<flag> / Читать флаги: Window.flags.<flag>
]]

local url = "https://raw.githubusercontent.com/Sasha2611Killer/ui-librarys/refs/heads/main/wally%20v2"
local library = loadstring(game:HttpGet(url))()

if type(library) ~= "table" then
    warn("[Wally v2] Library failed to load / Библиотека не загрузилась")
    return
end

local Window = library:CreateWindow("My Script", {}) -- underlinecolor = "rainbow" for rainbow / для радуги

Window:Section("Main") -- section header / заголовок секции

local MyToggle = Window:Toggle("Enable Feature", { -- toggle / переключатель
    default = false; -- default state / состояние по умолчанию
    flag    = "my_toggle"; -- flag name / имя флага
}, function(state)
    print("Toggle ->", state)
end)

-- MyToggle.Set(MyToggle, true) -- enable programmatically / включить программно

local MyButton = Window:Button("Click Me", function() -- button / кнопка
    print("Button pressed!")
end)

-- MyButton.Fire() -- press programmatically / нажать программно

Window:Box("Text Input", { -- text box / текстовое поле
    type    = "text"; -- input type / тип ввода
    default = ""; -- default text / текст по умолчанию
    flag    = "my_text"; -- flag name / имя флага
}, function(value, old, focusLost)
    print("Text box ->", value)
end)

Window:Box("Number Input", { -- number box / числовое поле
    type    = "number"; -- input type / тип ввода
    default = 5; -- default value / значение по умолчанию
    min     = 0; -- min value / минимум
    max     = 100; -- max value / максимум
    flag    = "my_number"; -- flag name / имя флага
}, function(value)
    print("Number box ->", value)
end)

Window:Bind("Toggle Key", { -- keybind / привязка клавиши
    default = Enum.KeyCode.F; -- default key / клавиша по умолчанию
    kbonly  = true; -- keyboard only / только клавиатура
    flag    = "my_bind"; -- flag name / имя флага
}, function()
    print("Bind pressed!")
end)

local MySlider = Window:Slider("WalkSpeed", { -- slider / ползунок
    default = 16; -- default value / значение по умолчанию
    min     = 1; -- min value / минимум
    max     = 100; -- max value / максимум
    precise = false; -- true = decimals / true = десятичные значения
    flag    = "my_slider"; -- flag name / имя флага
}, function(value)
    print("Slider ->", value)
end)

-- MySlider.Set(MySlider, 50) -- set value programmatically / выставить значение программно

Window:Section("Extras") -- section header / заголовок секции

local MyDropdown = Window:Dropdown("Select Option", { -- dropdown / выпадающий список
    list = {"Option A", "Option B", "Option C"}; -- list items / элементы списка
    flag = "my_dropdown"; -- flag name / имя флага
}, function(value)
    print("Dropdown ->", value)
end)

-- MyDropdown.Refresh(MyDropdown, {"New 1", "New 2"}) -- refresh list / обновить список

local reloadSearch, searchBox = Window:SearchBox("Search items...", { -- search box / поиск по списку
    list = {"Apple", "Banana", "Cherry", "Date", "Elderberry"}; -- search list / список для поиска
    flag = "my_search"; -- flag name / имя флага
}, function(value)
    print("Search selected ->", value)
end)

-- reloadSearch({"New A", "New B", "New C"}) -- refresh search list / обновить список поиска
