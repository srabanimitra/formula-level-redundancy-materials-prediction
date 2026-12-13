# Materials Project API key setup

The notebooks query the Materials Project API. **Never commit a live API key.**

## Google Colab
1. Open the notebook in Colab.
2. Open the Secrets panel (key icon).
3. Add a secret named `MP_API_KEY` containing your Materials Project API key.
4. Enable notebook access to that secret.
5. Run the notebook from the top.

## Local Jupyter / terminal
Set an environment variable before starting Jupyter. For example, in PowerShell:

```powershell
$env:MP_API_KEY = "YOUR_KEY"
jupyter lab
```

The notebooks read the key from Colab Secrets or the `MP_API_KEY` environment variable. Do not put the key in notebook cells, README files, screenshots, or Git history. If a key has already been exposed in a notebook or shared file, revoke it in your Materials Project account and create a new one.
