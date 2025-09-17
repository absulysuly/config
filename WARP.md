# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Quick Start (Start Here Every Session)

Since you're using the no-sign-in free version of Warp, run this command first in every new session:

```powershell
& "C:\Users\HB LAPTOP STORE\Documents\scripts\setup.ps1"
```

This will:
- Navigate to your AI projects folder
- Check your development environment (Node.js, Git)
- Display current environment status

## Your Development Environment

### Key Directories
- **Config folder**: `C:\Users\HB LAPTOP STORE\Documents\config` (current location)
- **Active projects**: `C:\Users\HB LAPTOP STORE\Documents\ai-projects`
- **Setup scripts**: `C:\Users\HB LAPTOP STORE\Documents\scripts`
- **Templates**: `C:\Users\HB LAPTOP STORE\Documents\templates` (if exists)

### Current Projects
- **eventra-draft**: Event management application
- **task-manager**: Task management system

## Common Development Commands

### Navigation
```powershell
# Go to projects folder
cd "C:\Users\HB LAPTOP STORE\Documents\ai-projects"

# Go to specific project
cd "C:\Users\HB LAPTOP STORE\Documents\ai-projects\eventra-draft"
cd "C:\Users\HB LAPTOP STORE\Documents\ai-projects\task-manager"

# Return to config folder
cd "C:\Users\HB LAPTOP STORE\Documents\config"
```

### Project Setup (for new projects)
```powershell
# Create new project
cd "C:\Users\HB LAPTOP STORE\Documents\ai-projects"
mkdir new-project-name
cd new-project-name

# Initialize Node.js project (if applicable)
npm init -y

# Start development server (common pattern)
npm run dev
```

### Environment Health Check
```powershell
# Quick environment check
node --version
npm --version
git --version

# Check if Git is configured
git config --global user.name
git config --global user.email
```

## System Configuration

### Operating System
- **Platform**: Windows
- **Shell**: PowerShell 5.1.26100.6584
- **Home Directory**: `C:\Users\HB LAPTOP STORE`

### Development Stack
Based on your setup script and projects:
- **Runtime**: Node.js (with NPM)
- **Version Control**: Git
- **Project Structure**: AI/Web development projects

## Daily Startup Routine

Follow the routine in `daily-startup.md`:

1. **Run Setup Script**: `& "C:\Users\HB LAPTOP STORE\Documents\scripts\setup.ps1"`
2. **Navigate to Current Project**: Use the project directories above
3. **Health Check**: Run `npm run dev` or equivalent
4. **Ready to Develop**: Keep Warp terminal open, start building!

## Resuming Interrupted Work

### If You Need to Pause Mid-Conversation

**Quick Save State:**
```powershell
# Save current progress (replace 'project-name' and 'task description')
& "C:\Users\HB LAPTOP STORE\Documents\scripts\save-state.ps1" -ProjectName "eventra-draft" -TaskDescription "Adding user authentication"
```

**Manual Save:**
1. Copy the template: `conversation-state-template.md`
2. Fill in your current progress
3. Save as: `states/project-name-state-YYYY-MM-DD.md`

### To Resume Where You Left Off

1. Navigate to config folder: `cd "C:\Users\HB LAPTOP STORE\Documents\config"`
2. List your saved states: `dir states`
3. Share the relevant state file with Warp
4. Say: *"Please help me continue from where I left off"*

## Important Notes for Future Warp Sessions

1. **Always start with the setup script** - this restores your environment context
2. **Projects are in `ai-projects` folder** - navigate there for active development
3. **This config folder contains your persistent setup** - reference it when needed
4. **Save conversation state when pausing** - use the save-state script for continuity
5. **No sign-in required** - all configuration is stored locally in these files

## Troubleshooting

### If Node.js is missing
```powershell
# Download and install from nodejs.org
# Then verify installation
node --version
npm --version
```

### If Git is not configured
```powershell
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### If projects don't start
```powershell
cd "project-directory"
npm install  # Install dependencies
npm run dev  # Start development server
```

## Project-Specific Rules

When working on AI projects:
- Use modern JavaScript/TypeScript practices
- Follow consistent naming conventions
- Keep configuration files in project roots
- Use descriptive commit messages
- Test changes before committing

## Architecture Notes

This is a **personal development configuration repository** that contains:

- **Setup automation**: Scripts to quickly restore development environment
- **Project organization**: Structured approach to AI/web projects  
- **Documentation**: Persistent guides for consistent development workflow
- **Environment management**: Windows PowerShell-based development setup

The architecture focuses on **quick restoration** of development context since Warp doesn't persist state between sessions in the free tier.