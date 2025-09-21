# 🧠 Odoo Dev Setup – VS Code Ready

> Développement Odoo optimisé avec VS Code – configuration prête à l’emploi pour modules POS et projets SaaS.

## 🇫🇷 Présentation

Ce dépôt contient une configuration complète pour développer sur Odoo avec **Visual Studio Code**. Il inclut :

- Un fichier `launch.json` pour le **debug Python** avec `odoo-bin`
- Une structure de projet claire et modulaire
- Des fichiers `.env`, `odoo.conf`, et `README` prêts à l’usage
- Une approche orientée **produit** : branding, documentation, assets

## 🇬🇧 Overview

This repository provides a full setup to develop Odoo modules using **Visual Studio Code**. It includes:

- A `launch.json` file for **Python debugging** with `odoo-bin`
- Clean and modular project structure
- Ready-to-use `.env`, `odoo.conf`, and documentation
- A **product-oriented** approach: branding, assets, and README

---

## ⚙️ Configuration VS Code

Le fichier `.vscode/launch.json` permet de lancer Odoo directement depuis VS Code avec debug intégré.

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: Odoo16 for Loic TEKEU",
            "type": "debugpy",
            "request": "launch",
            "stopOnEntry": false,
            "python": "C:\\Program Files\\odoo\\python\\python.exe",
            "console": "integratedTerminal",
            "program": "${workspaceRoot}\\odoo-bin",
            "args": [
                "--config=${workspaceRoot}\\odoo.conf"
            ],
            "cwd": "${workspaceRoot}",
            "env": {},
            "envFile": "${workspaceRoot}/.env"
        }
    ]
}
