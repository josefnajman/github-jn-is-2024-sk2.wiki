
## Základní git příkazy
- `git clone`
- `git fetch`
- `git branch`
- `git pull`
- `git push`

## Indetifikace pro Git

### Ověření, jak je to nastaveno aktuálně
- `git config user.name`
- `git config user.email`

### Nastavení vaší identifikace pro commity na školních počítačích
- `git config user.name "Josef Najman"`
- `git config user.email "josef.najman@tul.cz"`

#### Nastavení vaší identifikace na domácích počítačích
- `git config --global user.name "Josef Najman"`
- `git config --global user.email "josef.najman@tul.cz"`

### Zrušení identifikace (pro všechny repa v počítači)
- `git config --global --unset user.name`
- `git config --global --unset user.email`
