# Backup and restore

Run both with `execute_luau` on the `Edit` datamodel.

## Backup

Change `TASK` and `targets`. Back up a whole model or ScreenGui if you will change several things inside it. For a large map, back up only the part you will change.

```lua
local TASK = "ShopFix_20270101"
local targets = {
	game.ServerScriptService.ShopServer,
	game.StarterGui.ShopGui,
}

local storage = game:GetService("ServerStorage")
local name = "Before_" .. TASK
if storage:FindFirstChild(name) then
	return name .. " already exists. Pick a new name."
end

local folder = Instance.new("Folder")
folder.Name = name
for _, original in ipairs(targets) do
	local copy = original:Clone()
	assert(copy, original:GetFullName() .. " cannot be cloned (Archivable is off)")
	copy:SetAttribute("BackupPath", original:GetFullName())
	local all = copy:GetDescendants()
	table.insert(all, copy)
	for _, item in ipairs(all) do
		if item:IsA("BaseScript") then
			item:SetAttribute("BackupEnabled", item.Enabled)
			item.Enabled = false -- a backup must never run
		end
	end
	copy.Parent = folder
end
folder.Parent = storage
return name .. ": " .. #folder:GetChildren() .. " of " .. #targets .. " saved"
```

Check that the two numbers match before editing. Descendants with `Archivable` off are skipped by `Clone`.

## Restore

Tell the user what will go back, and that later changes to the same object will be undone too. `BackupPath` on each copy says where it came from.

### Only a script's code changed

This keeps the script object, so references to it still work.

```lua
local backup = game.ServerStorage.Before_ShopFix_20270101.ShopServer
local current = game.ServerScriptService.ShopServer
current.Source = backup.Source
return current.Source == backup.Source
```

### A model, UI, or a script with children changed

This swaps the object and keeps the replaced version, so the restore can be undone. ObjectValues or welds outside the object that pointed to the old one must be pointed at the new one.

```lua
local backup = game.ServerStorage.Before_ShopFix_20270101.ShopGui
local current = game.StarterGui.ShopGui

local restored = backup:Clone()
local all = restored:GetDescendants()
table.insert(all, restored)
for _, item in ipairs(all) do
	local enabled = item:GetAttribute("BackupEnabled")
	if item:IsA("BaseScript") and enabled ~= nil then
		item.Enabled = enabled
		item:SetAttribute("BackupEnabled", nil)
	end
end
restored:SetAttribute("BackupPath", nil)

local replaced = Instance.new("Folder")
replaced.Name = "Replaced_" .. current.Name .. "_" .. os.date("%Y%m%d_%H%M%S")
replaced.Parent = game:GetService("ServerStorage")
local parent = current.Parent
current.Parent = replaced
restored.Parent = parent
return restored:GetFullName() .. " restored, old version in " .. replaced.Name
```
