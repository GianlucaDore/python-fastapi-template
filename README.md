# 🚀 Template Python + fastAPI backend application

Questo progetto utilizza **pyenv** per gestire la versione di Python e **pipenv** per creare l’ambiente virtuale e installare le dipendenze.

---

## ✅ Prerequisiti

- **Git** installato
- **Python** (versione globale, qualsiasi)
- **pyenv** (gestione versioni Python)
- **pipenv** (gestione virtualenv e dipendenze)
- **Build tools** per compilare Python (Linux/macOS: `build-essential`, `zlib1g-dev`, `libssl-dev`, ecc.)

---

## 📂 Struttura del progetto

- `.python-version` → contiene la versione Python richiesta (es. `3.11.7`)
- `Pipfile` → definisce le dipendenze del progetto
- `Pipfile.lock` → blocca le versioni delle dipendenze
- `.env.example` → fornisce un esempio di come l'env file dovrebbe essere popolato

---

# ⚙️ Setup progetto

Visualizza la versione python richiesta dal progetto:
```
cat .python-version
```
Installa con pyenv la versione richiesta (es. "3.11.7"):
```
pyenv install 3.11.7
```
Imposta la versione locale per il progetto:

```
cd /python-fastapi-template
pyenv local 3.11.7
```
Verifica che la versione installata sia corretta:
```
python -V
```

Crea il virtualenv usando il Python di pyenv:

```
pipenv --python $(pyenv which python)
```
Installa le dipendenze dal Pipfile:

```
pipenv install
```
Verifica:
```
pipenv --venv          # percorso del venv
pipenv --py            # interprete usato
pipenv run python -V   # versione Python
```
# ▶️ Avviare l’applicazione

Usa gli script definiti nel Pipfile:
```
pipenv run dev    # avvio in modalità sviluppo
pipenv run prod   # avvio in produzione
```