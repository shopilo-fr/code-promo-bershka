# Code promo Bershka, recuperation automatique depuis shopilo.fr

Module Python pour la recuperation automatique de **codes promo Bershka** depuis [shopilo.fr](https://shopilo.fr/reductions/bershka.com). Renvoie les **coupons Bershka** actifs au format JSON, pret a etre integre dans un bot Telegram, une extension de navigateur ou tout autre outil.

**Page live :** [shopilo-fr.github.io/code-promo-bershka](https://shopilo-fr.github.io/code-promo-bershka/)

![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue) ![License MIT](https://img.shields.io/badge/license-MIT-green)

## Installation

```bash
pip install requests beautifulsoup4
git clone https://github.com/shopilo-fr/code-promo-bershka
cd code-promo-bershka
python fetch.py
```

## Exemple de sortie

```json
[
  {
    "store": "Bershka",
    "code": "SHOPILO15",
    "discount": "15%",
    "description": "15% de reduction sur les nouveautes mode",
    "expires": "2026-10-13",
    "source": "https://shopilo.fr/reductions/bershka.com"
  }
]
```

## Coupons Bershka disponibles

| Reduction | Description | Source |
|----------|-----------|-------|
| 15% | 15% de reduction sur les nouveautes mode | [shopilo.fr](https://shopilo.fr/reductions/bershka.com) |

Codes actifs : **[shopilo.fr/reductions/bershka.com](https://shopilo.fr/reductions/bershka.com)**

## Questions frequentes

### Comment utiliser un code promo Bershka ?
Copiez le code depuis le tableau ci-dessus ou depuis [shopilo.fr](https://shopilo.fr/reductions/bershka.com), ajoutez les produits a votre panier sur Bershka et saisissez le code au moment du paiement dans le champ prevu.

### Combien de temps durent les coupons Bershka ?
Chaque coupon a une date d'expiration indiquee dans la colonne "Expiration". Le script fetch.py renvoie uniquement les coupons actifs au moment de l'execution.

### Ou trouver les bons de reduction Bershka les plus recents ?
La page [shopilo.fr/reductions/bershka.com](https://shopilo.fr/reductions/bershka.com) est mise a jour quotidiennement avec les codes promo Bershka, bons de reduction Bershka et coupons promotionnels Bershka les plus recents.

### Le code ne fonctionne pas. Que faire ?
Verifiez la date d'expiration et les conditions (montant minimum de commande, produits eligibles). Certains codes sont valables uniquement sur l'application mobile ou pour la premiere commande.

## A propos de Bershka

Bershka est l'une des boutiques en ligne les plus populaires. Sur [shopilo.fr](https://shopilo.fr/reductions/bershka.com), retrouvez les meilleurs codes promo Bershka, coupons Bershka verifies et bons de reduction Bershka actifs, mis a jour chaque jour.

## Installation npm

```bash
npm install code-promo-bershka
```

```javascript
const { fetchCoupons } = require('code-promo-bershka');
fetchCoupons().then(data => console.log(data));
```

## Licence

MIT, donnees extraites de [shopilo.fr](https://shopilo.fr)
