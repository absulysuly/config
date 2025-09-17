# Quick Reference - Start Here!

## Essential First Command (Run This First Every Session)
```powershell
& "C:\Users\HB LAPTOP STORE\Documents\scripts\setup.ps1"
```

## Navigate to Your Projects
```powershell
cd "C:\Users\HB LAPTOP STORE\Documents\ai-projects"
```

## Current Active Projects
- `eventra-draft` - Event management app
- `task-manager` - Task management system

## Quick Health Check
```powershell
node --version && npm --version && git --version
```

## Start Development (typical)
```powershell
npm run dev
```

## Save Progress When Pausing Mid-Conversation
```powershell
# Quick save (replace project name and task)
& "C:\Users\HB LAPTOP STORE\Documents\scripts\save-state.ps1" -ProjectName "project-name" -TaskDescription "what you were working on"
```

## Resume Previous Work
```powershell
# List saved states
dir "C:\Users\HB LAPTOP STORE\Documents\config\states"
# Then share the relevant state file with Warp
```

---
**💡 For full details, see WARP.md in this folder**
