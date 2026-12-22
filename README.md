# Machina-Intuitionis
Machina Intuitionis (Lat.) — Intuition Machine.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: What are your intuitions, Machina?" \
  | uvx machina-intuitionis \
    --provider-api-key=sk-proj-... \
    --github-token=ghp_... 
```

Or, with a local pip installation:
```bash
pip install machina-intuitionis
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
machina-intuitionis multilogue.txt
```
Or:
```bash
machina-intuitionis multilogue.txt > output.txt
```
Or:
```bash
machina-intuitionis multilogue.txt > tmp && mv tmp multilogue.txt
```
Or:
```bash
cat multilogue.txt new_turn.txt | machina-intuitionis
```
Or:
```bash
cat multilogue.txt new_turn.txt | machina-intuitionis > tmp && mv tmp multilogue.txt
```
Or: 
```bash
(cat multilogue.txt; echo:"Theodotos: What do you think, Machina-Intuitionis?") \
  | machina-intuitionis
```
Or:
```bash
cat multilogue.txt new_turn.txt | machina-intuitionis > tmp && mv tmp multilogue.txt
```
Or, if you have installed other machines:
```bash
cat multilogue.md | machina-intuitionis \
  | summarizing-machine | judging-machine > summary_judgment.md
```

Or use it in your Python code:
```Python
# Python
import machina_intuitionis
```
