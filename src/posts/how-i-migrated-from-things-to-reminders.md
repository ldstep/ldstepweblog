---
title: How I migrated from Things to Reminders
description:
date: 2026-12-12T10:45:18Z
tags:
   - posts
layout: layouts/post.njk
---
December 12, 2026

I recently switched from Things to Reminders. Reminders doesn't offer an import option, and I didn't want to move everything by hand, so I asked AI to help me write a script to automate it.

The result is an AppleScript that lets me pick an area in Things 3 and copies its open tasks into a matching list in Reminders. It carries over titles, notes, and due dates, using the deadline if there is one and the scheduled date if not.

A few things to know. The script only copies tasks, so the originals stay in Things. Running it twice on the same area creates duplicate reminders. It also copies repeating tasks without a due date, so I searched Things for my repeating tasks and used that list to fix them in Reminders.

Here's the script. Works for me, but test it on a small area first.

```applescript
tell application "Things3"
	-- Fetch area names
	set areaList to name of every area
	
	if areaList is {} then
		display dialog "No Areas found in Things." buttons {"OK"} default button "OK"
		return
	end if
end tell

-- Present selection prompt
set selectedArea to choose from list areaList with prompt "Select an Area to migrate to Reminders:" with title "Test Area Migration"

if selectedArea is false then return -- User canceled
set targetAreaName to item 1 of selectedArea

tell application "Things3"
	-- Get the chosen Area object
	set meArea to area targetAreaName
	
	-- Fetch open to-dos in this Area
	set areaToDos to (to dos of meArea whose status is open)
	
	if (count of areaToDos) is 0 then
		display dialog "No open tasks found in area: " & targetAreaName buttons {"OK"} default button "OK"
		return
	end if
end tell

-- Ensure list exists in Reminders
tell application "Reminders"
	if not (exists list targetAreaName) then
		make new list with properties {name:targetAreaName}
	end if
end tell

-- Create tasks in Reminders
tell application "Things3"
	repeat with aToDo in areaToDos
		set tName to name of aToDo
		set tNotes to notes of aToDo
		
		-- Check Deadline first, then fall back to Scheduled Date
		set tDate to due date of aToDo
		if tDate is missing value then
			set tDate to activation date of aToDo
		end if
		
		tell application "Reminders"
			set targetList to list targetAreaName
			if tDate is missing value then
				make new reminder at targetList with properties {name:tName, body:tNotes}
			else
				-- Use allday due date to prevent the 12:00 AM timestamp
				make new reminder at targetList with properties {name:tName, body:tNotes, allday due date:tDate}
			end if
		end tell
	end repeat
end tell

display dialog "Successfully migrated open tasks from '" & targetAreaName & "' to Reminders!" buttons {"OK"} default button "OK"
```