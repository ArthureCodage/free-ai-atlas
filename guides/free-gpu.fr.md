# GPU gratuits : Kaggle et Google Colab

[English](free-gpu.md)

Kaggle Notebooks et Google Colab permettent d’exécuter du code sur un GPU dans le cloud, gratuitement. Ce n’est pas une location de machine : les deux services fixent des limites et peuvent les modifier. Les limites ci-dessous ont été vérifiées dans la documentation officielle le **2026-12-31**.

## Lequel choisir?

| | Kaggle Notebooks | Google Colab (gratuit) |
|---|---|---|
| GPU | Un Tesla P100 ou deux Tesla T4 | Variable, non garanti |
| Quota GPU | 30 heures par semaine, parfois plus | Non publié, variable |
| Session la plus longue | 12 heures (9 heures sur TPU) | 12 heures au maximum, selon la disponibilité et l’utilisation |
| Fichiers conservés | Jusqu’à 20 Go dans `/kaggle/working` | La machine virtuelle est supprimée; copie tes résultats ailleurs |
| Convient pour | Un travail planifié avec un quota connu | Des essais rapides et des notebooks rangés dans Google Drive |

**Commence par Kaggle** si tu veux un quota sur lequel t’organiser. Choisis Colab pour une courte expérience ou si tu travailles déjà dans Google Drive.

## Commencer sur Kaggle

1. Connecte-toi à [Kaggle](https://www.kaggle.com/code) et crée un notebook.
2. Dans les réglages du notebook, ouvre **Session options** et choisis un GPU sous **Accelerator**. Si aucun GPU n’est proposé, regarde si ton compte doit encore être vérifié.
3. Lance la [vérification du GPU](#vérifier-le-gpu) ci-dessous.
4. Écris les fichiers à garder dans `/kaggle/working`.
5. Pour un long calcul, utilise **Save Version**, puis **Save & Run All**. Tout le notebook est réexécuté dans une session séparée.
6. Arrête la session interactive quand tu as terminé.

## Commencer sur Google Colab

1. Ouvre [Google Colab](https://colab.research.google.com/) et crée un notebook.
2. Choisis **Exécution > Modifier le type d’exécution**, puis sélectionne un GPU.
3. Lance la vérification du GPU ci-dessous.
4. Télécharge tes résultats ou copie-les dans Google Drive avant la fin de la session.
5. Quand tu as terminé, déconnecte et supprime l’environnement d’exécution depuis le menu **Exécution**.

## Vérifier le GPU

Exécute ceci dans une cellule du notebook :

```python
!nvidia-smi
```

Le résultat indique le modèle du GPU et sa mémoire. Si la commande échoue, aucun GPU n’est attaché à la session.

## Faire durer le quota

- Prépare et teste ton code sur CPU, puis active le GPU.
- N’utilise pas de GPU pour pandas ou scikit-learn : Kaggle précise qu’ils n’en profitent pas.
- Sur Kaggle, arrête toi-même la session. Si tu fermes l’onglet, elle continue jusqu’au délai d’inactivité, et ce temps compte dans ton quota.
- Ne te fie pas à un délai d’inactivité précis. La documentation de Kaggle indique 20 minutes sur une page et 60 minutes sur une autre.
- Sur Kaggle, utilise **Quick Save** pour enregistrer ton travail sans réexécuter le notebook.
- Enregistre des points de reprise pendant les longs entraînements pour pouvoir continuer après une déconnexion.

## Règles et confidentialité

- Les environnements Colab gratuits n’autorisent pas le contrôle à distance, comme SSH, ni un usage qui passe surtout par une interface web plutôt que par le notebook. Un générateur d’images avec sa propre interface web peut donc être arrêté sans avertissement.
- Colab interdit aussi d’utiliser plusieurs comptes pour contourner ses limites.
- Aucun des deux services ne convient pour héberger une application ou une API.
- Ton code et tes données sont traités sur les serveurs du fournisseur. N’y envoie ni secrets ni données confidentielles, et vérifie la visibilité d’un notebook avant de le partager.
- Monter Google Drive dans Colab donne au code du notebook accès à tes fichiers Drive. Fais-le seulement avec du code de confiance.

## Sources officielles

- [Kaggle : utilisation efficace des GPU](https://www.kaggle.com/docs/efficient-gpu-usage)
- [Kaggle : notebooks et caractéristiques techniques](https://www.kaggle.com/docs/notebooks)
- [FAQ de Google Colab](https://research.google.com/colaboratory/faq.html)

Pour exécuter des modèles sur ton propre ordinateur, consulte les [recommandations matérielles](hardware-recommendations.md) (en anglais).
