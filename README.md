# Portfolio

Personal portfolio website for Josue Rojas. Built with React, deployed via AWS Amplify.

## Prerequisites

- Windows Terminal + PowerShell 7
- Node.js managed via fnm (see setup below)

## Windows Dev Environment Setup

### 1. Install Windows Terminal and PowerShell 7

```powershell
winget install Microsoft.WindowsTerminal
winget install Microsoft.PowerShell
```

Reopen in PowerShell 7 (`pwsh`) before continuing.

### 2. Allow local scripts to run

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### 3. Install fnm

```powershell
winget install Schniz.fnm
```

Add fnm to your PowerShell profile:

```powershell
notepad $PROFILE
```

Paste this line and save:

```powershell
fnm env --use-on-cd --shell powershell | Out-String | Invoke-Expression
```

Restart your terminal.

### 4. Install Node and npm

```powershell
fnm install --lts
fnm use --lts
fnm default <version>      # e.g. fnm default 20.11.0
npm install -g npm@latest
```

### 5. Install TypeScript

```powershell
npm install -g typescript ts-node
```

### 6. Verify everything

```powershell
node --version
npm --version
tsc --version
ts-node --version
```

---

## Node Version Management (fnm)

### Check current state

```powershell
fnm --version              # confirm fnm is working
node --version             # current active Node version
fnm list                   # locally installed versions
fnm list-remote            # all available versions
```

### Install a version

```powershell
fnm install --lts          # latest LTS
fnm install 20             # latest Node 20.x
fnm install 20.11.0        # exact version
```

### Switch versions

```powershell
fnm use --lts
fnm use 20
fnm use 20.11.0
```

### Set a default (persists across terminals)

```powershell
fnm default 20.11.0
```

### Update npm

```powershell
npm install -g npm@latest
```

### Per-project pinning

Create a `.nvmrc` file in the project root:

```
20.11.0
```

fnm will auto-switch to that version when you `cd` into the project (requires `--use-on-cd` in your profile).

### Uninstall a version

```powershell
fnm uninstall 18.20.0
```

### Typical upgrade workflow

```powershell
fnm install --lts
fnm default <new-version>
fnm uninstall <old-version>    # optional cleanup
npm install -g npm@latest
```

> **LTS schedule:** Node releases a new LTS every October. Even-numbered versions (18, 20, 22) are LTS — prefer these for stability.

---

## Running the Project

```bash
npm install         # install dependencies
npm start           # Vite dev server at http://localhost:3000
npm run build       # production build (outputs to dist/)
npm run preview     # preview production build locally
```

## Testing the Site Locally

1. **Install dependencies** (first time or after pulling changes):
   ```bash
   npm install
   ```

2. **Start the dev server:**
   ```bash
   npm start
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

3. **Check each section of the page:**
   - Header / navigation links
   - About
   - Resume (work history, skills)
   - Portfolio (project cards)
   - Testimonials
   - Contact form

4. **Test a production build** before deploying:
   ```bash
   npm run build
   npm run preview
   ```
   Open the URL printed in the terminal (typically [http://localhost:4173](http://localhost:4173)) and verify everything looks correct.

> **Note:** `npm` requires fnm to be initialized. Run `fnm env --use-on-cd --shell powershell | Out-String | Invoke-Expression` in your PowerShell profile, or use PowerShell 7 where fnm is already configured.
