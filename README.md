# Anode — Thème VS Code

Thème Visual Studio Code aux couleurs de la charte graphique **Anode** :
violet `#6B54FF`, manilla `#ECF890`, sombre `#1A1B23`, crème `#FFF7EF`.

Trois variantes sont fournies :

| Thème | Pour |
|---|---|
| **Anode Dark** | le quotidien — fond sombre `#1A1B23`, la variante phare |
| **Anode Dark (Fort Contraste)** | fond plus profond `#0A0B0F`, texte blanc pur, hairlines renforcées |
| **Anode Light** | fond off-white `#FAFAFA` (lime/bleu/cyan assombris pour rester lisibles) |

La barre de statut violette `#6B54FF` (texte crème) est la signature commune aux
trois thèmes.

## Palette

| Rôle | Hex | Usage syntaxe (dark) |
|---|---|---|
| Primaire (anode-700) | `#6B54FF` | barre de statut, boutons, sélection |
| Violet clair (anode-400) | `#A895F7` | mots-clés, tags, focus |
| Manilla / lime | `#ECF890` | chaînes, curseur, badge, décorateurs |
| Bleu clair (anode-blue) | `#C5DBFF` | fonctions, attributs |
| Cyan (info) | `#36C5F1` | types, classes, interfaces |
| Ambre (warning) | `#ECB22D` | nombres, constantes, booléens |
| Pale purple (anode-300) | `#C7B5F3` | propriétés, opérateurs |
| Vert (success) | `#2FB67C` | diffs ajoutés, git |
| Rouge (error) | `#E01E5A` | erreurs, diffs supprimés |
| Sombre (anode-950) | `#1A1B23` | fond éditeur |
| Crème (anode-cream) | `#FFF7EF` | texte sur la barre de statut violette |

Alignée sur le Design System officiel (`Anode.fig`) et sur l'app Pulse.

## Installation

### En développement (recommandé pour tester)

```bash
git clone git@github.com:antoine-anode/vsCode-Theme-Anode.git
cd vsCode-Theme-Anode
# ouvrir le dossier dans VS Code puis F5 (Extension Development Host),
# ou créer un lien symbolique dans les extensions :
ln -s "$PWD" ~/.vscode/extensions/anode-theme
```

Puis `⌘K ⌘T` (Palette → « Color Theme ») → choisir **Anode Dark**.

### Packager un `.vsix`

```bash
npm install -g @vscode/vsce
vsce package
code --install-extension anode-theme-0.1.0.vsix
```

## Réglages conseillés (optionnel)

Le thème ne force pas de police (bonne pratique). Pour un rendu proche de l'app,
ajouter dans les `settings.json` :

```jsonc
{
  "editor.fontLigatures": true,
  "editor.semanticHighlighting.enabled": true
}
```

> Rappel de marque : **Gasoek One** est réservé au titrage (display, uppercase)
> et n'est **pas** une police de code. **Poppins** est la police de texte de la
> marque. Pour l'éditeur, garder une police à chasse fixe (JetBrains Mono,
> Fira Code…).

## Licence

MIT.
